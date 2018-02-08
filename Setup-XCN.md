# Ubuntu 14.04

- Run the [install scripts from xcn-setup](https://github.com/artistech-inc/xcn-setup)
- This will NOT install Java8.
  - Install [Java8 JDK from Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) by downloading it and installing it manually
  - Install [sdkman](http://sdkman.io/install.html)
    - `curl -s "https://get.sdkman.io" | bash`
    - `source "$HOME/.sdkman/bin/sdkman-init.sh"`
    - `sdk install java`
    - `sdk install maven`
    - Make the sdkman Java available at the system level by putting it in the PATH
      - `sudo ln -s $HOME/.sdkman/candidates/java/current/bin/java /usr/local/bin/java`
      - may require changing permissions on the .sdkman directory: `chmod -R 755 $HOME/.sdkman`


# Ubuntu 16.04

- Run the [install scripts from xcn-setup](https://github.com/artistech-inc/xcn-setup)

# Ubuntu later than 16.04

Not supported at the XCN-level, at some point emane stops compiling.