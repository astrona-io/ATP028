# ATP028 — Linux Fundamentals

An Astrona **training path**: a course track that groups training series
(`ATSxxx`) as its domains. Each stage in `path.yaml` is one domain and points
at the repository that teaches it. Linux Fundamentals is an Astrona course,
not a certification exam, so the domains and weights are Astrona's own and
`examPreparation` is off.

| Stage | Domain | Weight | Content | Status |
| --- | --- | --- | --- | --- |
| STG001 | Linux And The Shell | 10 % | [ATS148](https://github.com/astrona-io/ATS148) | Draft, labs not yet tested |
| STG002 | Files And The Filesystem | 20 % | [ATS149](https://github.com/astrona-io/ATS149) | Draft, labs not yet tested |
| STG003 | Users, Groups And Permissions | 20 % | [ATS150](https://github.com/astrona-io/ATS150) | Draft, labs not yet tested |
| STG004 | Text, Pipes And The Environment | 15 % | [ATS151](https://github.com/astrona-io/ATS151) | Draft, labs not yet tested |
| STG005 | Processes And Services | 20 % | [ATS152](https://github.com/astrona-io/ATS152) | Draft, labs not yet tested |
| STG006 | Packages, Disks And Remote Access | 15 % | [ATS153](https://github.com/astrona-io/ATS153) | Draft, labs not yet tested |

Every playground and lab is an Ubuntu 24.04 QEMU virtual machine. The pages
use Debian and Ubuntu commands, with notes for Fedora and RHEL. The source for
every fact is the manual pages of the tools, <https://manpages.ubuntu.com/>.

The site picks it up through [astrona-content](https://github.com/astrona-io/astrona-content):
a file in `courses/` that points at this repository, and the content sync
builds the course: one section per stage, one module per `modules:` entry of
the stage repository's `astrona.yaml`.
