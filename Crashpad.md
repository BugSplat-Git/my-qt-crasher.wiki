
## Install Google's depot_tools ([ref](https://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html#_setting_up))

**MacOS**

* `git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git`
* `sudo echo "export PATH=/path/to/depot_tools:$PATH" >> ~/.zshrc`

## Get the Crashpad source ([ref](https://chromium.googlesource.com/crashpad/crashpad/+/HEAD/doc/developing.md))

### Initial checkout
* `mkdir ~/crashpad`
* `cd ~/crashpad`
* `fetch crashpad`

### Subsequent checkouts
* `cd ~/crashpad/crashpad`
* `git pull -r`
* `gclient sync`

### Building
* `cd ~/crashpad/crashpad`
* `gn gen out/Default`
* `ninja -C out/Default`

### Building Shared Libraries ([ref](https://stackoverflow.com/questions/55302553/how-to-build-dynamic-shared-libraries-of-crashpad))

**Windows**

After running `gn gen out\Default`, you can edit the `out\Default\toolchain.ninja` file to add extra compiler flags to the command for the cc and cxx rules.
``` ninja
rule cc
  command = ninja -t msvc -e environment.amd64 -- cl.exe ... ${cflags} ${cflags_c} /c ...
                                 add the /MD compiler flag after the others, here ^
```

