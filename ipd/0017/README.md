---
authors: Robert Mustacchi <rm@fingolfin.org>, Andy Fiddaman <illumos@fiddaman.net>
state: draft
---

# IPD 17 SMF Runtime Directory Creation Support

When writing a daemon, a common problem is that one needs to create a
directory for that daemon, such as `/var/run/<daemon-specific dir>` as
part of the daemon starting up. However, often the permissions on
`/var/run` or on other directories are such that a daemon needs to do
that with root privileges. This makes the ability to specify a user,
group, and privileges in an SMF manifest file, less valuable.

Other software in this space, like systemd, has added functionality so
that a service can have a number of [directories to be created
automatically](https://www.freedesktop.org/software/systemd/man/systemd.exec.html#RuntimeDirectory=).
This has proven useful and folks have asked for similar functionality in
illumos.

This IPD proposes extending SMF to support such a mechanism and make
this a first class feature that's supported and usable when writing
SMF manifests on illumos.

## Goals

This facility should provide the following:

1. The ability to freely specify the path that should be created.
2. The ability to override the default user, group, and directory
permissions.
3. A way for a program to refer to this, such as through the
environment.
4. The ability to try and make sure that directory is empty on start.

It's worth taking these goals apart a little bit and contrasting them
with other implementations. While the systemd implementation constrains
the general location and provides semantics for specific classes of
directories, in our case, we'd rather allow this to be flexible. People
running illumos often have software that comes from many different
prefixes in the system, whether that be `/usr`, `/opt`, or something
that they use for themselves. As a result, it seems like allowing
flexibility here, which mimics existing use, is important.

With the second goal, because not all services start up with the user
and group specified in their start method, but instead will change their
user and group ids, allowing the directories to match that of the end
state of the process is useful. As this can be used to create arbitrary
directories, there may be cases where one needs to create a specific
directory that's owned by root or to make sure a sticky bit is present.

The third option is useful for software where such options are
overridable in the environment. This allows for less logic to have to be
placed into a start method which wraps this.

Finally, the fourth goal is for software which often has PID files or is
expecting the directory that it receives to be empty. Please see the
Design Considerations section further on for more on this and the trade
offs.

## SMF Details

Concretely, I propose we add a new section to a service manifest that
can be specified at both a service and an instance level. This entry
will be called `managed_paths` and will allow one to specify one or more
`directory` entries. While we only have specified directories at the
moment, in the future one could also manage files or other contents in
this way. Each `directory` entry will have the following fields:

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| path | yes | N/A | The directory path to create (subject to SMF method token expansion) |
| user | no | `method_credential.user` | user to own the directory |
| group | no | `method_credential.group` | group to own the directory |
| mode | no | 0770 | Permissions for the directory, as an octal string |
| env | no | none | Environment variable to export `path` in |
| empty | no | false | Ensure the target directory is empty on start up |

The `mode` is an octal string, and allows the set-uid, set-gid, and
sticky bits to be specified along with the desired mode. The `env` value
must not be empty, must not contain `=` and must not use the reserved
`SMF_` prefix. These are validated when the manifest is imported and
again when the entry is processed. When the method context uses
an RBAC profile rather than a credential, the uid and gid from the
matching profile entry are used by default. A profile entry which doesn't
include a uid leaves the method running as `root`, and so `root` will be
used. When no method context exists the init defaults of `root`/`root`
apply, matching the start method.

Semantically, this operation will only occur when a service transitions
to being **online**. Generally, that means before a `start` method is
invoked by `svc.startd`. However, if we had support for other types of
services and restarters such as a periodic one (like exists in Solaris
for cron-like activity), then that restarter would also theoretically be
able to honor this and make sure that they existed. Initially only
`svc.startd` will process managed paths. Delegated restarters such as
`inetd` will ignore them. See Future Work.

The entries are read from the instance's running snapshot, so changes
take effect on the next start after a `refresh`, in the same way as
other method configuration.

Here's an example of what it might look like:

```
<managed_paths>
	<directory path='/var/run/foobar' empty='true' />
	<directory path='/var/db/mydb-%i' env='DB_PATH' />
	<directory path='/var/tmp/unreadable' mode='0000'
	    user='noaccess' group='noaccess' />
</managed_paths>
```

When the default instance of this service is started, it would make sure that
three directories are created: `/var/run/foobar`, `/var/db/mydb-default`, and
`/var/tmp/unreadable`. It would clear out the contents of
`/var/run/foobar`. Finally, `/var/tmp/unreadable` would be created with
the user and group `noaccess` and it would have its permissions set such
that nobody could access it.

When this process occurs, the system will take the following steps for
each entry in `managed_paths`:

1. It will make sure that the directory `path` is created and any
directories leading up to it. `path` is subject to the standard SMF
token expansion (`%r`, `%s`, `%i`, `%f`, properties, and escaping). This
allows for folks to embed the instance and service name into it, or a
property, much like is done for the start method. The expanded path
must be absolute and must not contain `.`, `..` or empty components. A
token that can't be expanded, or a property token that expands to an
empty string and would end up leaving an empty component (e.g.
`/var/%{config/dir}` becoming `/var/`), will be treated as a configuration
error and nothing will be done to the path.

2. For any intermediate directory that does not exist, the system will
create it such that it is owned by the user `root`, the group `root`,
and have the permissions `0755`. If a directory already exists, the
system will not change the permissions or ownership on it. For example,
if `/var/run/foobar` were the directory, then it would not change
anything on `/var` or `/var/run`.

3. It will make sure that the user and group on the directory is set to
the one specified. If the optional `user` and `group` properties are
missing, then it will use the one from the `method_credential` that
applies to the start method. Similarly, it will set the permissions on
the directory to `mode`. An important consideration here is what happens
if this directory already exists. In that case, the system will still
change the permissions and ownership.  See the Design Considerations
section for more on this choice of behavior. Whenever this changes the
ownership or permissions of a directory that already existed, the old
and new values will be recorded in both the service's log and the
restarter's log.

4. If `env` is set, then the resulting path
that was created will end up set in the environment variable specified,
for every method of the service and not only the start method, so that
a stop or refresh method can find the same directory. An empty `env`
value will be rejected. When the environment variable already exists, then the
system will create a new value by appending the generated value,
separated by a `:`. This allows directories to be added to the PATH, or
allow multiple directories to be added to the same service-specific
name.

5. If the `empty` value is set to true, then after creating the
directory, we will attempt to recursively remove all contents inside of
it, if the directory already existed. This exists for services that may
use a PID file or similar construct. This is a best effort, meaning that
anything that was present before the emptying process began will be
removed, but if something is added by some other entity while cleaning,
then it is not guaranteed to be removed. During this process, symlinks
will explicitly not be followed. Please see the Design Considerations
section for more discussion on the rationale for this.

Any failure while processing an entry will be logged to the service's
log and will place the instance in maintenance without running the
start method. Directories will be created, modified and emptied before
every run of the start method, including automatic restarts. Nothing
will be done at refresh or stop, and nothing will ever be removed when a
service stops or is deleted. The work will be done by `svc.startd`
itself before the method is forked, so it will not be subject to the
method's timeout.

### Ordering

The set of entries in `managed_paths` is inherently ordered based on the
order of the entries in the service manifest. The `managed_paths`
section can contain multiple entries, these are processed in order. This
allows dependent directories to be created with the expected
permissions. For example, this allows someone to specify first
`/var/run/myservice` and then follow it with `/var/run/myservice/data`.

If there is more than one `managed_paths` section in a service, then
they will be concatenated together; the DTD permits any number of
`managed_paths` blocks on both the service and instance elements. All
**service** level `managed_paths` will be processed before **instance**
level `managed_paths`.

When entries are added to the environment, the starting environment will
be that as described by the `environment` section of the Method Context
(see [`smf_method(7)`](https://illumos.org/man/7/smf_method)). This means
that when checking if an environment variable exists for appending, then
anything described there such as `PATH` will already exist.

### Repository Representation

Each service or instance with managed paths will have a single property group
named `managed_paths` of type `framework`. Each `directory` will be created as
a set of numbered properties with the same index, `path_0`, and optionally
`user_0`, `group_0`, `mode_0`, `env_0` and `empty_0` for the first entry, then
`path_1` for the next, etc.. Indices will start at zero and be contiguous, and
the property group won't hold anything else. `svc.startd` will refuse to start
an instance whose group does not meet those rules. That way if there is a
gap left by an administrator deleting a property, we get an explicit
failure. Multiple `managed_paths` blocks will be concatenated at import.

As mentioned, the group type will be `framework`, so modifying it will
require the `solaris.smf.modify.framework` authorization. Any property
groups called `managed_paths` which have a different type will be ignored
so that managed path entries can only be created by holders of this
authorisation. This is the same authorisation which already allows changing
a service's method context, so there is no new exposure here.

The existing per-property merge logic in `svccfg` doesn't know anything
about groups of properties tied together by an index so we need to deal
with this somehow. If we just continued to merge one property at a time
we could end up with `path_0` being wrongly paired with an `empty_0` from
a different entry in a newer manifest. To prevent that from occurring,
`svccfg` will always treat this `managed_paths` group as a single unit.
That means that applying a profile that contains `managed_paths` will
replace the whole group at that level, and that importing a new version of
a manifest will replace the whole group if it is hasn't changed since the
last import. If it has been modified, it will be left alone and a conflict
will be reported.

#### Alternatives Considered

One property group per directory, with a name derived from the path,
was suggested in the discussion of the first draft. The attraction of that
is that an instance could override a service level entry, and we wouldn't
have to do anything to the existing upgrade and profile logic. It wasn't
chosen because property groups are unordered and order matters for nested
directories and so on.

A single multi-valued property, as used for the method environment,
would keep order but needs a fairly complex representation of all of
the attributes into one string.

Evaluating `$VAR` references in the method environment, as an alternative
to appending with `:`, was also suggested. It's more flexible, because a
directory could be placed at the start of `PATH`, but it isn't upgrade safe
since the meaning of any existing environment value that contains a `$`
could change.

## Examples

The following show how existing services would use the facility. Each
"before" is quoted from the tree named.

### nginx (OmniOS extra)

The start method is only there to create a temporary directory.

```
[ -d /tmp/.nginx ] || mkdir /tmp/.nginx
chmod 700 /tmp/.nginx
exec ${NGINX} -c ${CONF_FILE} 2>&1
```

With managed paths the directory would move out of `/tmp`, be emptied on
each start and be owned by the start method's credential (`nginx`), with no
`user` or `group` needed on the entry.

```
<managed_paths>
	<directory path='/var/run/nginx' mode='0700' empty='true' />
</managed_paths>
```

The method script would then contain nothing but the `exec`.

### zrepl (OmniOS extra)

```
mkdir -p /var/run/zrepl/stdinserver
chmod 700 /var/run/zrepl /var/run/zrepl/stdinserver
/opt/ooce/zrepl/bin/zrepl --config "$2" daemon &
```

Both levels need mode `0700`, so both would be listed, parent first. If
we only had the second directory then the parent would be created if
missing with mode `0755`.

```
<managed_paths>
	<directory path='/var/run/zrepl' mode='0700' />
	<directory path='/var/run/zrepl/stdinserver' mode='0700' />
</managed_paths>
```

### rpcbind and ilbd (illumos-gate)

Both daemons start as `root` and create `/var/run/daemon` in C before
dropping privileges. From `usr/src/cmd/rpcbind/rpcbind.c`:

```
if (mkdir(daemon_dir, DAEMON_DIR_MODE) == 0 || errno == EEXIST) {
	chmod(daemon_dir, DAEMON_DIR_MODE);
	chown(daemon_dir, DAEMON_UID, DAEMON_GID);
}
```

The comment above the same code in `ilbd_main.c` says that this is the
reason `ilbd` starts as `root`. Each manifest would instead carry:

```
<managed_paths>
	<directory path='/var/run/daemon' user='daemon' group='daemon'
	    mode='0755' />
</managed_paths>
```

`rpcbind` could then drop `file_chown`, `file_chown_self` and `file_owner`
from its method privileges. The directory is shared between services, so
`empty` would not be appropriate here.

### varpd (illumos-gate)

`usr/src/cmd/varpd/varpd.c` creates `/var/run/varpd` with mode `0700` and
changes its ownership to `netadm`. The manifest has no method credential.

```
<managed_paths>
	<directory path='/var/run/varpd' user='netadm' group='netadm'
	    mode='0700' />
</managed_paths>
```

### A per-instance data directory

A database service with one instance per cluster would create each data
directory and tell the daemon where it is through the environment.

```
<service name='database/exampledb' type='service' version='1'>
	<managed_paths>
		<directory path='/var/run/exampledb' mode='0755' />
	</managed_paths>
	<instance name='main' enabled='false'>
		<managed_paths>
			<directory path='%{config/datadir}' mode='0700'
			    env='PGDATA' />
		</managed_paths>
	</instance>
</service>
```

## Design Considerations

This section of the IPD goes through some of the rationale behind why we
chose some of the design decisions that we made, contrasts them with the
choices made by systemd, and discusses various trade offs and open
questions in the design.

### Full Paths vs. Logical Directories

One of the first considerations that we had was the use of full paths
and a more generic facility versus logical service-level needs. For
example, systemd has specific options that cover creating a
configuration directory, a run-time directory, logs, etc. As a result,
it hardcodes the prefix of resulting locations for those options.

A degree of uniformity in the system is important for users and
administrators. When all configuration, logs, etc. are in the same
location this makes the system more approachable and usable. However,
the question is should the service framework enforce this or not.

If we survey many illumos distributions, they do not use a single prefix
for delivering software. Different bundles of software, deliver into a
different prefix and have different preferences for how this is
configured. For example:

* `pkgsrc` delivers software into `/opt/local` including binaries and
configuration, but uses `/var` for run-time information such as the
`pkgin` database, and services.

* The `ooce` package set takes a different approach. While most data is
installed under `/opt/ooce`, configuration lives in `/etc/opt/ooce`, and
various software in `/var` is found with the `/opt/ooce` directory
appended to collect it all.

* The core OpenIndiana, OmniOS, and SFE repositories are more
traditional, using `/usr`, `/var`, and `/etc` in a similar way. Each
owns parts of that corresponding name space.

Based on all these differences, it seems that there is value in allowing
illumos distributions to continue to deliver service manifests in a way
that is specific to their environment and their druthers. While illumos
does have recommended locations for all of the different pieces (e.g.
[`filesystem(7)`](https://illumos.org/man/7/filesystem)), there are
multiple ways to integrate packages and there's value in retaining this
flexibility. If we picked something, at least some of the above would
have to change and be frustrated by that. In general, I believe that SMF
should allow one to implement their desired policy, but not force it.

From a different perspective, another reason to have flexibility is that
there are a number of services that run to actually mount `/var` and
other directories. If we were to hardcode paths, we would probably have
to create something separate for services that run before early manifest
import.

### Behavior on Built-In Methods

Today, there are two special methods that are documented in SMF. These
are `:kill` and `:true`. These respectively send a contract a specified
signal and always succeed.

In general, it is assumed that `:kill` is never used for the start
method and is only used as part of a stop method. While this is assumed
to generally only be used for the stop method due to the requirement of
having a contract and it not making sense for a start method, that isn't
a strict requirement.

The `:true` method is used in a large number of services; however, most
often for a `stop` or `refresh` method. There are a handful of milestones
and other services that use `:true` for a start method.

Today, both of these are handled in special ways in the startd code. For
example, when they occur we do not gather the method context at all
because we do not fork and exec a method. It seems like we should always
support creating the directories. There could be several transient-style
services where creating directories of the correct permissions is
useful.

The risk in doing this is that we now gather the associated method context
early when we didn't before. To keep that risk to services which opt in, the
method context is only gathered early when the instance has managed paths. A
`:true` service with managed paths and an invalid method context (e.g. a user
that does not exist) will now end up in maintenance, where it would have
succeeded before. In particular, a service without managed paths keeps the
current behavior and, importantly, it doesn't do name service lookups in its
start path, which is important for services that run early in boot. Stop
methods are unchanged, so a broken context won't prevent a service from
stopping.

### Environment Variables

In our current design, we always source the SMF method context
environment variables before appending any created directories to the
corresponding environment variables. There are a few design questions
worth considering:

1. Should multiple path entries be allowed to edit the same environment
variable?
2. Should these append or clobber the environment?
3. Should these occur before the method context sets the environment or
should the method context replace any entries that already exist?

If we look at systemd, it does allow multiple entries to be created,
however it only allows for specific environment variables that it
controls to be used based on the type of path it has created. Here we
considered a few different things:

* It is useful to be able to have multiple paths join together similar
to what systemd has done.

* Various services have their own environment variables that they handle
which can be directories and take them from the environment. For
example, postgres supports the
[`PGDATA`](https://www.postgresql.org/docs/12/app-postgres.html)
environment variable which tells it where the data directory for the
database is. Being able to create that directory for a specific
instance, using the token expansion, and then setting the appropriate
environment variable further reduces the complexity of the start
method.

* Because we want to allow for the appending of variables, it seems like
it makes more semantic sense to start from the existing method. This
would allow certain things like the `PATH` or other directory based
environment variables to be updated based on per-instance values.

These different ideas lead to the following behavior. Multiple entries may
specify the same variable and each appends in the order they're processed,
separated by a `:`. Additions always append to, and never replace, the
Method Context environment. Since the Method Context is always defined to
set the environment to a known state, it forms the base environment and
managed paths amend it. That base includes the default method environment
(`PATH=/usr/sbin:/usr/bin` and the variables that come from
`/etc/default/init`), so exporting a directory into `PATH` will extend the
default path rather than replacing it.

### Existing Directories: Ownership and Permissions

Currently, the system treats intermediate directories and the final
specified directory of a path in different ways when it comes to
permissions and ownership. Mainly that we don't change existing
intermediate directories and that we always change existing final
directories.

The first thing we should think about is should we actually update the
permissions and ownership of the final directory in a path. This invites
a clash between a service and an administrator and multiple conflicting
services. The first of these is a case where an administrator has set
the permissions to the opposite of what the service intends to. This
could happen intentionally or unintentionally. In the intentional case, if
we do this, then we will clobber their intent; however, part of the goal
of using the `managed_paths` functionality is to move regular
maintenance of this into the service itself.

Another reason to support changing the permissions and ownership of an
existing service is service upgrade. A service may have been introduced
that incorrectly ran as `root` or as `nobody` that was then switched to
running as a dedicated service user. It would be useful if an update to
the manifest file then took care of this. Otherwise it's likely that an
updated manifest would send a service into maintenance. For example if
`/var/run/myservice` was owned by root, but the service changed to run
as the user `myservice`, then the system would not function correctly.

Another consideration is what this means for service with overlapping
directory structures. For example, if service 1 wants to use the path
`/var/run/net` and another service wants to use `/var/run/net/foobar`.
While this kind of configuration isn't recommended, it is certainly
possible today and many start methods that are trying to create
corresponding directories are running as root already!

If the second service started first and created its directory path, then
we'd initially have `/var/run/net` owned by the user and group `root`
with the permissions `0755`. However, when the first service started up,
it'd change that to the service's user and group and probably `0770`,
thus cutting off access to the second service. This isn't great, but it's
not clear that because of this we should take active steps to prevent it
from happening as one could also create something where this makes sense.

One place where this gets messy though is the question of ownership of
the files and directories that exist in the directory. systemd says that
it will always recursively change the ownership of contents under the
directory to match the parent, with an optimization where nothing is
done when everything already matches. This is tricky - recursively
changing ownership requires a privileged walk over data that others may
be able to influence, with all of the TOCTTOU concerns discussed below,
and it makes the overlapping-services problem worse. The main argument in
its favour is the service upgrade feature. When we upgrade a service and
change the user, it would be useful if it then had full control over all
the files and subdirectories that it owned.

If we don't do this initially, the common runtime-directory case is
already covered by `empty`, which produces a directory whose contents
will be created under the new credentials. Should the service-upgrade use
case prove important in practise, a `chown_contents` boolean attribute
can be added compatibly later, with the systemd-style optimization.

### Cleaning Directories

The current option to clean directories out is a variant of a feature
that systemd has. When a directory represents a runtime directory
(something located under `/run`) then when the service unit stops or a
user issues a command, then all of the directory contents will be
cleaned up from that last directory component. For example, if you
created `/run/foo/bar`, everything under `/run/foo/bar` would be cleaned
up, but `/run/foo` would not be touched.

While considering this, there were a few different things that we
thought about. There are a few observations that we were thinking about:

1. A common use case for this is daemons which have PID files.

2. These are often created on `tmpfs` backed files, but aren't always.

3. We need to worry about not just a crash of the system, but also if
`svc.startd` crashes, how do we know to make sure everything is in a
good state for the service.

4. Sometimes when a new BE is created, there will be runfiles or lock
files caught from the old environment and copied into the new one,
leaving behind things to clean up.

As a result, we thought about allowing services to opt into something
being cleaned up when the service starts. This does a few useful things:

1. It makes it so that all of the logic around the directories only
happens in the `start` method, simplifying the mental model around how
the feature works. This means that we have less state tracking code and
clean up.

2. Even if `svc.startd` or `svc.configd` crashes while we're in the
middle of an operation, because this is only happening on start up, we
don't need to worry about tracking the state of what should have been
cleaned up.

3. If the system crashed and the directory wasn't backed by a `tmpfs` or
other memory-based file system, it will still be cleaned up.

One of the big complexities around this is the rather obvious thing
we're creating to screw ourselves up. If two services overlap and both
specify cleaning behavior (regardless of on start or stop), then they
will end up removing each others files. We considered doing a few things
here like state tracking and only cleaning up when the last service that
specified a directory was done, but this felt like a major complication
and one of dubious value.

A fundamental reality is that any service that an administrator imports
basically has the power to remove arbitrary files in the file system in
its start method. While, this method certainly makes it easier, it also
makes it more visible. While it's true that we are punting this problem
onto the folks packaging software, I'm not sure that's any less true
than it already was.

For that reason, no prefix denylist is applied when creating or cleaning
directories. It is difficult to produce a complete list and a manifest is
already privileged input. There are structural safeguards - for example
the expanded path must be absolute and may not contain `.` or `..`,
symbolic links are refused and cleaning doesn't follow symbolic links. A
mount point inside a directory being emptied causes the removal to fail
and the service to enter maintenance, rather than the mounted filesystem
being cleaned. Entries that were encountered before the mount point will
already have been removed by then.

The root of a ZFS dataset can be emptied, and its snapshots are not
affected, as long as the dataset's `snapdir` property has its default
value of `hidden`. With `snapdir=visible` the `.zfs` directory appears
in the listing and cannot be removed, so emptying fails in the same way
as for a mount point and the service enters maintenance.

A service level entry with `empty` set and no `%i` in its path will be
emptied whenever any instance of the service starts, which is rarely
what is wanted for a service with more than one instance.

Directories that a package delivers should remain packaged and not
use the `managed_paths` functionality.

Furthermore, a directory is only emptied when it already existed. To
deal with things still being written to the directory while it is being
removed we make several passes across it as long as something was
removed, with a limit so we won't just scan indefinitely.

### Other Security Considerations

When walking a directory tree, there is an inherent [TOCTTOU
vulnerability](https://en.wikipedia.org/wiki/Time-of-check_to_time-of-use).
For example, if someone maliciously replaces a directory with a symbolic
link or similar, that can be a trickier thing to handle. This is
addressed by doing all manipulation of the permissions and ownership
using operations on file descriptors (e.g. fchown(2), fchmod(2), etc.)
and using openat(2) to move forward one directory component at a time.

However, if something else has elevated permissions, being root on the
intermediate path, or an administrator has set a service to run on a
user-controlled path, then it's not clear if there's a lot that we can
do to prevent something malicious from happening. Even if we take care
of creating our directories, there's nothing that stops something else
from manipulating those.

Symbolic links are not permitted at any component of a managed path. Each
component is opened with `O_NOFOLLOW` so that a symbolic link
anywhere in the path make the start method fail and puts the service into
maintenance. This is stricter than what a start method running `mkdir -p`
would do, but it removes the ability to redirect the privileged chown,
chmod, and cleaning operations with a link.

A managed path should not be placed below a directory that other users
can write to, such as `/tmp`. Any existing final directory is deliberately
adopted, even if the ownership is wrong. A directory created by another
user would be taken over along with the contents, unless `empty` is set.
whoever owns it, so a directory that another user created there first
This behavior is necessary for the upgrade case described earlier.

## Resolved Questions

This section records the answers to questions that earlier drafts left
open:

1. Recursive chowning of a directory's contents is not part of the
initial implementation. See the `Existing Directories: Ownership and
Permissions` section for the rationale.

2. No prefix denylist is applied when creating or cleaning directories.
Such a list could never be complete. Refer to `Cleaning Directories` for
details on the safeguards that will be used.

3. Symbolic links are not allowed at any component of a managed path. See
the `Other Security Considerations` section.

4. An empty `env` value will be rejected, so that there is only one way
to say that nothing is exported.

5. Changes to the ownership or permissions of an existing directory will
be logged to both the service's log and the restarter's log.

6. The property group will be modifiable with
`solaris.smf.modify.framework`. See `Repository Representation`.

7. Entries will be stored as numbered properties in one property group,
and an instance will add to, and not override, the service's entries.
See `Repository Representation` and `Alternatives Considered`.

8. The user and group are not checked for permission to remove the
contents of a directory that is being emptied. Removing files left
behind by a different user is one of the reasons for the feature.

9. If any token can't be expanded, this is treated as a configuration error
which leaves the instance in maintenance.

## Future Work

* The logic could move into `librestart` so that `inetd` and other
  delegated restarters can adopt it. What emptying should mean for a
  service that is started once per connection needs be determined,
  however.
* A `chown_contents` attribute, as described in `Existing Directories:
  Ownership and Permissions`.
* Managing files as well as directories.
* A way for an instance to replace or remove a service level entry.

## Stability

The `managed_paths` and `directory` elements, their attributes and the
behavior described here will be committed interfaces, documented in
`smf_method(7)`.

## Documentation

The feature is documented in a new Managed Paths subsection of
[`smf_method(7)`](https://illumos.org/man/7/smf_method), alongside the
existing Method Context wording. The `managed_paths` and `directory`
elements are added to the service bundle DTD,
`/usr/share/lib/xml/dtd/service_bundle.dtd.1`, and a `pg_pattern`
template for the new property group is added to the global service
template so that `svccfg describe` can explain it.

## Testing

A new unit test will cover the mechanical parts of this, for example
import, export and upgrade and how groups are merged and conflicts are
resolved.

The runtime behavior in `svc.startd` requires a live system and is
verified manually.

