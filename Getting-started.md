### Install prebuilt module

````
npm install webrtc-native --save
````

### Prerequisite software

#### Windows

````
You must build with Visual Studio 2013 Update 4, no other versions are supported.
You must have Windows 7 x64 or later. x86 OSs are unsupported.
You must run "npm install" with administrator privileges.
````
- [Git](http://git-scm.com/)

- [Python 2.7.x](https://www.python.org/downloads/)

- [Visual Studio Community 2013 with Update 5](https://www.visualstudio.com/downloads/download-visual-studio-vs)

- [Windows 10 SDK](https://dev.windows.com/en-us/downloads/windows-10-sdk)

- [DirectX SDK](https://www.microsoft.com/en-us/download/details.aspx?id=6812)

#### OS X
````
XCode 3.0 or higher
````

#### Linux (Ubuntu, Fedora, ...)

Checkout [prerequisites](https://chromium.googlesource.com/chromium/src/+/master/docs/linux_build_instructions_prerequisites.md)


### Building from source

````
git clone https://github.com/vmolsa/webrtc-native
cd webrtc-native
export BUILD_WEBRTC=true
npm install
````