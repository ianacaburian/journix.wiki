## Issue: CMake configuration with Xcode generator
**Environment**
- Working in "juce-flakes" dir with "juce-flakes/flake.nix" file.
- Ran following in `nix develop` shell.
- CMake configuration with default generator works fine:
```
(nix:pg-shell-env) Ians-iMac:juce-flakes iancaburian$ cmake -B builds
CPP: /Users/iancaburian/repos/journix/juce-flakes/result/Build/CMake
-- Configuring done
-- Generating done
-- Build files have been written to: /Users/iancaburian/repos/journix/juce-flakes/builds
```

**Problem**
- CMake configuration with Xcode generator does not work:
```
(nix:pg-shell-env) Ians-iMac:juce-flakes iancaburian$ cmake -G Xcode -B builds
-- The C compiler identification is unknown
-- The CXX compiler identification is Clang 11.1.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - failed
-- Check for working C compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ld
-- Check for working C compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ld - broken
CMake Error at /nix/store/z9q5kjbwdg497il2ahmkw2s5miybjlvr-cmake-3.25.3/share/cmake-3.25/Modules/CMakeTestCCompiler.cmake:70 (message):
  The C compiler

    "/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ld"

  is not able to compile a simple test program.

  It fails with the following output:

    Change Dir: /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi
    
    Run Build Command(s):/usr/bin/xcodebuild -project CMAKE_TRY_COMPILE.xcodeproj build -target cmTC_9b9e9 -parallelizeTargets -configuration Debug -hideShellScriptEnvironment && 2023-08-29 02:58:39.716 xcodebuild[55073:14365699] DVTCoreDeviceEnabledState: DVTCoreDeviceEnabledState_Disabled set via user default (DVTEnableCoreDevice=disabled)
    Command line invocation:
        /Applications/Xcode.app/Contents/Developer/usr/bin/xcodebuild -project CMAKE_TRY_COMPILE.xcodeproj build -target cmTC_9b9e9 -parallelizeTargets -configuration Debug -hideShellScriptEnvironment
    
    User defaults from command line:
        HideShellScriptEnvironment = YES
        IDEPackageSupportUseBuiltinSCM = YES
    
    Computing target dependency graph and provisioning inputs
    
    Create build description
    Build description signature: 46c4f25cd7444e81460f55ffafbcce84
    Build description path: /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/XCBuildData/46c4f25cd7444e81460f55ffafbcce84.xcbuilddata
    
    note: Building targets in dependency order
    warning: The macOS deployment target 'MACOSX_DEPLOYMENT_TARGET' is set to 10.12, but the range of supported deployment target versions is 10.13 to 13.3.99.
    CreateBuildDirectory /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build
        cd /Users/iancaburian/Repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/CMAKE_TRY_COMPILE.xcodeproj
        builtin-create-build-directory /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build
    
    CreateBuildDirectory /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/Debug
        cd /Users/iancaburian/Repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/CMAKE_TRY_COMPILE.xcodeproj
        builtin-create-build-directory /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/Debug
    
    CreateBuildDirectory /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/EagerLinkingTBDs/Debug
        cd /Users/iancaburian/Repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/CMAKE_TRY_COMPILE.xcodeproj
        builtin-create-build-directory /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/EagerLinkingTBDs/Debug
    
    /Users/iancaburian/Repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/CMAKE_TRY_COMPILE.xcodeproj: warning: The macOS deployment target 'MACOSX_DEPLOYMENT_TARGET' is set to 10.12, but the range of supported deployment target versions is 10.13 to 13.3.99. (in target 'cmTC_9b9e9' from project 'CMAKE_TRY_COMPILE')
    CompileC /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/Objects-normal/x86_64/testCCompiler.o /Users/iancaburian/Repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/testCCompiler.c normal x86_64 c com.apple.compilers.llvm.clang.1_0.compiler (in target 'cmTC_9b9e9' from project 'CMAKE_TRY_COMPILE')
        cd /Users/iancaburian/Repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi
        clang -x c -target x86_64-apple-macos10.12 -fmessage-length\=0 -fdiagnostics-show-note-include-stack -fmacro-backtrace-limit\=0 -Wno-trigraphs -fpascal-strings -O0 -Wno-missing-field-initializers -Wno-missing-prototypes -Wno-return-type -Wno-missing-braces -Wparentheses -Wswitch -Wno-unused-function -Wno-unused-label -Wno-unused-parameter -Wno-unused-variable -Wunused-value -Wno-empty-body -Wno-uninitialized -Wno-unknown-pragmas -Wno-shadow -Wno-four-char-constants -Wno-conversion -Wno-constant-conversion -Wno-int-conversion -Wno-bool-conversion -Wno-enum-conversion -Wno-float-conversion -Wno-non-literal-null-conversion -Wno-objc-literal-conversion -Wshorten-64-to-32 -Wpointer-sign -Wno-newline-eof -Wno-implicit-fallthrough -DCMAKE_INTDIR\=\"Debug\" -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX13.3.sdk -fasm-blocks -fstrict-aliasing -Wdeprecated-declarations -Wno-sign-conversion -Wno-infinite-recursion -Wno-comma -Wno-block-capture-autoreleasing -Wno-strict-prototypes -Wno-semicolon-before-method-body -I/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/Debug/include -I/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/DerivedSources-normal/x86_64 -I/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/DerivedSources/x86_64 -I/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/DerivedSources -F/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/Debug -MMD -MT dependencies -MF /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/Objects-normal/x86_64/testCCompiler.d --serialize-diagnostics /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/Objects-normal/x86_64/testCCompiler.dia -c /Users/iancaburian/Repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/testCCompiler.c -o /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/Objects-normal/x86_64/testCCompiler.o
    
    WriteAuxiliaryFile /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/Objects-normal/x86_64/cmTC_9b9e9.LinkFileList (in target 'cmTC_9b9e9' from project 'CMAKE_TRY_COMPILE')
        cd /Users/iancaburian/Repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi
        write-file /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/Objects-normal/x86_64/cmTC_9b9e9.LinkFileList
    
    Ld /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/Debug/cmTC_9b9e9 normal (in target 'cmTC_9b9e9' from project 'CMAKE_TRY_COMPILE')
        cd /Users/iancaburian/Repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi
        /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ld -Xlinker -reproducible -target x86_64-apple-macos10.12 -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX13.3.sdk -L/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/EagerLinkingTBDs/Debug -L/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/Debug -F/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/EagerLinkingTBDs/Debug -F/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/Debug -filelist /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/Objects-normal/x86_64/cmTC_9b9e9.LinkFileList -Xlinker -no_deduplicate -Wl,-search_paths_first -Wl,-headerpad_max_install_names -Xlinker -dependency_info -Xlinker /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/build/cmTC_9b9e9.build/Debug/Objects-normal/x86_64/cmTC_9b9e9_dependency_info.dat -o /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/Debug/cmTC_9b9e9
    ld: unknown option: -Xlinker
    
    ** BUILD FAILED **
    
    
    The following build commands failed:
        Ld /Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeScratch/TryCompile-pWc6hi/Debug/cmTC_9b9e9 normal (in target 'cmTC_9b9e9' from project 'CMAKE_TRY_COMPILE')
    (1 failure)
    
    

  

  CMake will not be able to correctly generate this project.
Call Stack (most recent call first):
  CMakeLists.txt:2 (project)


-- Configuring incomplete, errors occurred!
See also "/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeOutput.log".
See also "/Users/iancaburian/repos/journix/juce-flakes/builds/CMakeFiles/CMakeError.log".

```
- Solution should not have to involve custom toolchain file/config in CMake.
- Including `pkgs.xcodebuild6` does not work.
- Possible lead: reference Xcode.app in nix store as a nativeBuildInput (see 0.3 Add Xcode to nix store).
- Possible lead: find if there is an alternative `pkgs.mkShell` function that includes the necessary environment (similar to how `apple_sdk_11_0` has its own stdenv).
