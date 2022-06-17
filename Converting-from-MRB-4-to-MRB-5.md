# Upgrading a MRB 4 area to MRB 5

-   Remove existing MRB infrastructure:
    -   rm -rf build\_\* localProducts\* srcs/CMakeLists.txt
        srcs/.cmake_add_subdir srcs/.cmake_include_dirs srcs/.mrbversion
-   Add back CMakeLists.txt: `touch srcs/CMakeLists.txt`
-   Update setup_ots.sh
    -   Make sure that MRB setup uses MRB 5: `setup mrb v5_09_04` \# For
        example, use `ups list -aK+ mrb` to determine latest available
        version
    -   Change any instances of `source mrbSetEnv` to `mrbsetenv`
-   setup mrb v5_09_04
-   MRB_PROJECT=mu2edaq mrb newDev -f -q e20:s109:prof \# Check quals if
    unsure what to use
-   mrb uc
-   mrbsetenv
-   mrb uc \# yes, again
-   source setup_ots.sh
-   mz
