# Script Path, of how/when things operate

1. *intialTasks* function called
    - located in _f_common.cfg_ file

    - *IntialChecks* function called

      - located in *f_generalInfo.cfg* file

      - *scriptDependencyChecks* function callled
        - *lsbReleaseCheck* function called 
          - runs *packageManDetection* function 
            - detects if any of a series of well known package managers are installed and when it finds one, assigns that to the pmanager variable 
              - supported package managers:
                - apt *(Debian or Ubuntu)*
                - dnf *(Fedora)*
                - eopkg *(Solus)*
                - zypper *(openSUSE)*
          - checks if lsb support is installed and if not, installs it 
        - _wgetAndCurlCheck_
          - checks for and installs wget and/or curl, if needed       

2. obtainDistroInformation

	- _lsbReleaseInfo_ function 
  - _osreleaseInfo_ 


    - Gets information first from lsb, _lsbReleaseInfo_ is the function

    - **Info gathered**
      - _lsbDescription_: `$(lsb_release -sd )`
        - Seems like a "Full name" 
        - examples: 
          - Linux Mint 19.1 Tessa
  
      - _lsbRelease_: `$(lsb_release -sr)`
        - examples
          - 19.1  (for Mint 19.1 Tessa)
 
      - _lsbCodename_: `$(lsb_release -sc)`
        - Codename on Ubuntu
        - examples:
          - tessa  (for Linux Mint 19.1)
 
      - _lsbDistribID_: `$(lsb_release -si)`
        - examples:
          - LinuxMint 


    B) Gets more info based on /etc/os-release, _osreleaseInfo_ is the function

      - **Info gathered**
        - _OSRELEASE_NAME_:
          - code:`$(awk -F= '/^NAME=/ { print $2 }' /etc/os-release | tr -d \")`
          - examples: 
            - "Manjaro Linux", 
            - Fedora
            - (with double quotes) "Linux Mint"

        - _OSRELEASE_IDLIKE_:
          - code: `$(awk -F= '/^ID_LIKE=/ { print $2 }' /etc/os-release | tr -d \" )`
          - examples:
            - debian  (for ubuntu)
            - ubuntu  (for Linux Mint )

        - _OSRELEASE_ID_
          - code: `$(awk -F= '/^ID=/ { print $2 }' /etc/os-release | tr -d \")`
          - examples:
            - fedora
            - linuxmint 

        - OSRELEASE_VERSIONID_: 
          - code;`$(awk -F= '/^VERSION_ID=/ { print $2 }' /etc/os-release | tr -d \")`
          - examples:
            - 36   # (Fedora)
            - 20.04  # (Ubuntu)
            - "19.2"  (Mint .. includes double quotes)

        - _OSRELEASE_VERSION_
          - code:`$(awk -F= '/^VERSION=/ { print $2 }' /etc/os-release | tr -d \")`
          - example:
            - "19.2 (Tina)"  (with DQs for Linux Mint)

    - _Ubuntu specific check_

      - OSRELEASE_UBUNTU_CODENAME:
        - code: `$(grep "^UBUNTU_CODENAME=" /etc/os-release | cut -d '=' -f 2 | sed 's/\"//g' )`
        - example:
          - focal
          - jammy 


3. The __determineDistro__ function, is called to run a series of checks to determine the distro

    - the criteria includes:

      - prior obtained lsb and/or os-release information
      - special files such as /etc/fedora-release to detect Fedora (in this example)
      - MORE specific branch checking is done in the loop, when an if statement is triggered...
        - This could be checking what branch of openSUSE Leap it is, "is this Manjaro or Arch", or what release of Debian or Ubuntu it is ...etc etc 
      - __supported__ is the variable that is set to _yes_ or _no_
        - ALL distros that I currently support should have a _supported=_ variable set.
          - if it's a rolling release I should have a check to see the last time the distro was updated and if passed a certain period of time, displays a message to the user

4. specificChecks
  - _getDesktopInfoInxi_ function called
    - This is the code from Screenfetch and it's in /functions/info/f_desktopDetection.cfg

  - _cpuTypeDetection_ function called
    - determine if 32 or 64bit

	- _gtkVersionDetection_ function called
    - Detect GTK version





### getDesktopInfo

    - Uses XDG_CURRENT_DESKTOP to determine the Desktop Environment used.

5. distroBranchOutput

- Displays Distro and branch information to the user, about what is being detected

## lastUpdateCheck
