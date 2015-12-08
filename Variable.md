# RESIF  Variables

The workflow is designed to handle two specifics **roles**:

* `admin`: the UL HPC sysadmins wishing to initiate/complete a fully working _modules_ environement
* `user`: a (local or platform) user that wish to install/test the software he needs, either on his local machine or on the UL HPC platform 

The way the building/installation/testing process will be carried on shall be transparent (and as easy as possible) and independent of the considered role.

Then we define the following variables (to be used later on within a puppet module or a script) to configuration the complete 


      | Variable              | Description                               | Default                                                         |
      |-----------------------+-------------------------------------------+-----------------------------------------------------------------|
      | `$role`               | Current role         ['user','admin']     | "user"                                                          |
      | `$ebuser`             | User operating the process                | `whoami`                                                        |
      | `$ebgroup`            | Group                                     |                                                                 |
      | `$gh_ebuser`          | (opt.) Github user ['hpcugent','ULHPC']   | ULHPC                                                           |
      | `$git_ebframework`    | (opt.) Git URL for EB framework repo      |                                                                 |
      | `$git_ebblocks`       | (opt.) Git URL for EB Easyblocks repo     |                                                                 |
      | `$git_ebconfigs`      | (opt.) Git URL for EB Easyconfigs repo    |                                                                 |
      | `$branch_ebframework` | (opt.) Git branch for EB framework        | master                                                          |
      | `$branch_ebblocks     | (opt.) Git branch for EB Easyblocks       | master                                                          |
      | `$branch_ebconfigs    | (opt.) Git branch for EB Easyconfigs      | master                                                          |
      | `$srcpath`            | Source path for the conf. repository      | $HOME/resif/src                                                 |
      | `$swsets`             | Software set to deploy  ['core','ulhpc']  |                                                                 |
      | `$mns`                | Module Naming Scheme     ['flat',         | thematic                                                        |
      |                       | .              'hierarchy', 'thematic']   |                                                                 |
      | `$buildpath`          | (temporary) directories to host builds    | $HOME/resif/build                                               |
      | `$buildmode`          | Local build ('local') vs. job  ('job')    | local                                                           |
      | `$apps_root`          | Root directory for apps (modules & sw)    | /opt/apps                                                       |
      | `$release`            | Release branch or tag or commit to deploy | HEAD                                                            |
      | `$rootinstall`        | Root Installation directory               | <apps_root>/<branch>/<release>.<date>                           |
      | `$installpath`        | Install path for software packages and    | <rootinstall>/<swset>                                           |
      |                       | corresponding module files                |                                                                 |
      | `$subdir_software`    | (opt.) Software package subdirectory      | software                                                        |
      |                       | (in <installpath> )                       |                                                                 |
      | `$subdir_modules`     | (opt.) Corresponding Modulefiles          | modules                                                         |
      |                       | subdirectory (in <installpath> )          |                                                                 |
      | `$eb_sourcepath`      | Directory to store software sources       | <installpath>/sources                                           |
      |                       | and install files                         |                                                                 |
      | `$repository`         | Type of repository to store the .eb files | FileRepository                                                  |
      |                       | of the successfuly installed softwares    |                                                                 |
      | `$repositorypath`     | Path to this repository                   | <installpath>/eb_repo                                           |
      | `$logfile_format`     | Log directory name and log file name      | easybuild, easybuild-%(name)s-%(version)s-%(date)s.%(time)s.log |
      |                       | template (tuple)                          |                                                                 |
 
## Specific Configuration variables

### Local user/group deploying the infrastructure `$ebuser` `$ebgroup`

* all processes / jobs are run as this user
* all [sub]directory are assuming having read/write access for that user and/or group

Default values per role:

      | Variable | admin        | user     |
      |----------+--------------+----------|
      | $ebuser  | sw           | `whoami` |
      | $ebgroup | clusterusers |          |

### (optional) Alternative to the use of the Easybuild subtrees of the [`infrastructure`](https://gitlab.uni.lu/modules/infrastructure) repository

If you do not wish to use the Easybuild subtrees present in the [`modules-infrastructure`](https://gitlab.uni.lu/modules/infrastructure) repository, you might use the following alternative approaches:

* precising the [Github user](https://github.com/) that fork __all three__ Easybuild repositories _i.e_ `easybuild-{framework,easyblocks,easyconfigs}` -- see `$gh_ebuser`
    - in this case, you might wish also to customize the Git branch to consider -- see `$branch_eb{framework,blocks,configs}}`
* __[TODO]__ customizing the Git URLs for the Easybuild repositories -- see `$git_eb{framework,blocks,configs}}`
    - as above, you might wish also to customize the Git branch to consider -- see `$branch_eb{framework,blocks,configs}}`

#### Github user hosting the Easybuild git repository forks `$gh_ebuser`

If you do not wish to use the Easybuild subtrees present in the [`modules-infrastructure`](https://gitlab.uni.lu/modules/infrastructure) repository but rather your own [fork] of easybuild sources (_i.e._), you might precise here the GitHub user.

Default values per role:

      | Variable     | admin | user     |
      |--------------+-------+----------|
      | `$gh_ebuser` | ULHPC | hpcugent |

In particular in this case, we expect to find the following repository available:

* Easybuild Framework repository: `https://github.com/<gh_ebuser>/easybuild-framework`
* Easyblocks repository:          `https://github.com/<gh_ebuser>/easybuild-easyblocks`
* Easyconfigs repository:         `https://github.com/<gh_ebuser>/easybuild-easyconfigs`

For each of the above repository, you might wish to specialize the Git branch to consider (`master` by default) using the variables `$branch_eb{framework,blocks,configs}`.

### Top Source path `$srcpath`

The parent path of the directory in which the [`modules-infrastructure`](https://gitlab.uni.lu/modules/infrastructure) repository shall / has been cloned.
In particular, all operations (testing / building / installing) are operated from this directory.

The layout of this directory shall typically reflect the following topology:

     <srcpath>.
	    ├── Gemfile[.lock]   # bundler stuff
		├── README.md
		├── Rakefile         # main rakefile 
		├── VERSION          # current release of the repository
		├── bin/             # hold the scripts piloting all operations
		├── config/          # hold configurations
		│   ├── custom/      # Custom configurations, overriding default ones
		│   ├── swsets.yaml  # YAML definitions for the software sets
		├── easybuild/
		│   ├── easyblocks/  # git subtree for Easyblocks
		│   ├── easyconfigs/ # git subtree for Easyconfigs
		│   ├── framework/   # git subtree for EasyBuild framework
		└─  └── wiki/        # git subtree for the wiki


Default values per role:

      | Variable   | admin          | user             |
      |------------+----------------+------------------|
      | `$srcpath` | <ebuser>/resif | $HOME/.resif/src |

__See also__: [Layout and Versioning](layout-and-versioning.markdown)

### Software set to deploy `$swsets`

Management of software / module sets for which different policies applies, at least:

* `core`: set of software present by default, which deserve a special attention (automatic software testing reported on Cdash, etc.)
* `ulhpc`: in addition to core, all built software availaible to the users of the [UL HPC platform](http://hpc.uni.lu).

In practice, each software set is assigned a dedicated section of the YAML configuration file `software_sets.yaml` precising the software it holds, for instance:

```yaml
core:
  - GCC-4.8.1.eb
  - GCC-4.9.1.eb
ulhpc:
  - GCC-4.8.2.eb
```

We can imagine to extend the notion of software sets to match the expectations of a given research group in terms of software to be used on the platform, prior to its addition to the `core` set.

Default values per role:

      | Variable | admin | user |
      |----------+-------+------|
      | $swsets  | ulhpc |      | 

**TODO:** Fail if empty ?

### Module Naming Scheme `$mns`

The module naming scheme affect the way the modules (resp. the software packages) are organized behind the `<modulesroot>` (resp. the `<packageroot>`) directory.
In particular, they are installed in  their own subdirectory following the active module naming scheme, which can be one of the following:

      | Naming Scheme | Software package/Modulefiles subdirectory layout            | Example                                 |
      |---------------+--------------------------------------------------+----------------------------------------------------|
      | flat          | `<name>/<version>-<toolchain><versionsuffix>`               | OpenFOAM-2.1.1-goolf-1.4.10             |
      |               |                                                             | ABySS-1.3.4-ictce-5.3.0-Python-2.7.3    |
      | hierarchical  | `<moduleclass>/<toolchain>/<name>/<version>`                | CAE/goolf-2.1.1/OpenFOAM/2.1.1          |
      |               |                                                             | Bio/ictce-5.3.0/ABySS/1.3.4             |
      | thematic      | `<moduleclass>/<name>/<version>-<toolchain><versionsuffix>` | Bio/ABySS/1.3.4-ictce-5.3.0-Python-2.7.3|
      |               |                                                             | compiler/GCC/4.8.2                      |

Typical toolchains supported on the UL HPC platform includes (see also `eb --list-toolchains`):

* `goalf`: GCC, OpenMPI, ATLAS, ScaLAPACK, FFTW,
* `goolf`: as above, yet with OpenBLAS replacing ATLAS
* `goolfc`: as above, with CUDA
* `ictce`:  Intel Cluster Studio components with Intel Compilers, iMPI stack, iMKL

Default values for the active module naming scheme per role:

      | Variable | admin    | user     |
      |----------+----------+----------|
      | $mns     | thematic | thematic |

### Build path `$buildpath`

Each software package is (by default) built in a subdirectory of the specified buildpath under `<name>/<version>/<toolchain><versionsuffix>`

Using `/dev/shm` as build path can significantly speed up builds, if it is available and provides a sufficient amount of space.

Default values per role:

      | Variable   | admin                | user               |
      |------------+----------------------+--------------------|
      | $buildpath | <ebuser>/resif/build | $HOME/.resif/build |


### Build mode `$buildmode`

The way the software package are built, _i.e._ either locally (`local`) or via job submission on the platform (`job`). Default values per role:

      | Variable   | admin | user  |
      |------------+-------+-------|
      | $buildmode | local | local |

### Application Root directory `$apps_root`

The root directory hosting both the software package and the corresponding modules. Default values per role:

      | Variable   | admin     | user            |
      |------------+-----------+-----------------|
      | $apps_root | /opt/apps | /usr/local/apps |
   
### Release to deploy `$release` and corresponding sub-directory `$releasedir`

For all deploying situations, we wish to force the specification of a specific _release_ to consider corresponding to any valid git tag / commit / branch of the `$srcpath` repository with the following convention:

* if `$release == HEAD`, then deploy under the sub-directory named with the current branch _i.e._ `<branch>/v<MAJOR>.<MINOR>`
* if `$release` correspond to a tag, try to find it in the git branch (`production` most probably), then deploy under the sub-directory `tag/<tag>`
* otherwise, `$release` shall corresponds to a commit sha1. Use it as reference and deploy it under the sub-directory `commit/<sha1>`

Default values per role:

      | Variable    | admin or user             |
      |-------------+---------------------------|
      | $release    | HEAD                      |
      | $releasedir | <branch>/v<major>.<minor> |

_Ex_: `production/v0.6` 


### Root installation directory `$rootinstall`

Place holder for all installation. Default values per role:

      | Variable     | admin or user                   |
      |--------------+---------------------------------|
      | $rootinstall | <apps_root>/<releasedir>-<date> |

_Ex_: `/opt/apps/production/v0.6-20141117`

### Install path `$installpath`

The parent path of the directories in which EasyBuild installs software packages (_i.e._ `$subdir_software`) and the corresponding module files (_i.e._ `$subdir_modules`).
They are all installed under `<installpath>/modules/all`, and symlinks are installed in `<installpath>/modules/<moduleclass>`.

### Sources path `$eb_sourcepath`

The directory in which EasyBuild looks for software source and install files.

### Repository and repository path `$repository` `$repositorypath`

`$repository`: The type of repository that is going to be used to store the easyconfig files of the successfully installed software.  
`$repositorypath`: The path to this repository and depending of the type repostiry chosen, you can also specify a subdirectory in which store the files inside the repository (see below).

Different configurations possible:  
- Flat file repository:  
`$repository = FileRepository`  
`$repositorypath = <path>`  
where <path> is the path to a directory in which to store the files.
- Git repository:  
`$repository = GitRepository`  
`$repositorypath = <path>,<subdir>`  
where <path> is the path to the git repository (can be an url) and <subdir> is optional and defines a subdirectory in the git repository in which to store the files.
- SVN repository:  
`$repository = SvnRepository`  
`$repositorypath = <path>,<subdir>`  
where <path> is the path to the svn repository (can be an url) and <subdir> is optional and defines a subdirectory in the svn repository in which to store the files.

Note that to work properly, the SvnRepository and the GitRepository require some tools that are not installed by default. (See EasyBuild documentation for more details)

### Log file format `$logfile_format`

`$logfile_format` is a tuple specifying a directory name for the log files and a name template for the log files.

In both of these values, using the following string templates is supported:

- `%(name)s`: the name of the software package to install
- `%(version)s`: the version of the software package to install
- `%(date)s`: the date on which the installation was performed (in YYYYMMDD format, e.g. 20120324)
- `%(time)s`: the time at which the installation was started (in HHMMSS format, e.g. 214359)
