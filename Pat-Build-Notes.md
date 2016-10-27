## Build Dependencies

These steps are only required when updating Pat dependencies. Most development can utilize prebuilt binaries post on Amazon S3, http://openstudio-resources.s3.amazonaws.com/pat-dependencies2/. Follow these steps to build new packages and upload to the S3 location.

These commands are expected to work equivalently on Mac and Windows provided they are performed from the git bash shell on Windows. Critically, git bash provides the tar utility used to archive binaries in these instructions.

### Build a Ruby package that is relocatable or download a binary

I found that most Ruby installations are not relocatable. If you move the installation tree around, even on the same computer, things break. The reason for this seems to be two fold. One is that shebang lines get generated into the various ruby executables with hard paths to the installation. The second issue is that the ruby library path gets compiled in. This second thing is the real show stopper.

It turns out there is a configure option to fix the problem. Here is a procedure for a relacatable ruby build.

```
brew install ruby-build
export CONFIGURE_OPTS="--enable-load-relative"
ruby-build 2.0.0-p648 <path/to/ruby/install/ruby>
```

To prepare a package for S3 follow these steps. Consider automating this process.

```
# Note the "install" directory should contain a directory named "ruby".
# Inside "ruby" should be the install tree, bin, lib, etc.
cd /path/to/ruby/install 
tar -czf ruby-2.0.0-p648-darwin.tar.gz ruby
```

### Download a mongo db binary package

https://www.mongodb.com/dr/fastdl.mongodb.org/osx/mongodb-osx-ssl-x86_64-3.2.10.tgz/download

You can put this in your path and it will be sufficient to run openstudio-server outside of PAT. For that purpose I am also successful with brew install mongo.

To prepare a package for S3, start with the package from mongodb.com. We need to rename the package so that it is in a format that PAT expects.

```
mv mongodb-osx-x86_64-3.2.10 mongo
tar -czf mongodb-3.2.5-darwin.tar.gz mongo
```

### Build OpenStudio-Server docker branch

```
git clone https://github.com/NREL/OpenStudio-server.git
git checkout -t origin/dockerize
cd OpenStudio-server
```

--ruby-lib-path is a path to a directory containing the openstudio ruby bindings, which will have the name openstudio.bundle or openstudio.so depending on platform.

```
/path/to/ruby/bin/ruby ./bin/openstudio_meta  install_gems
/path/to/ruby/bin/ruby ./bin/openstudio_meta  start_local --ruby-lib-path=/path/to/openstudio.[bundle|so]/dir/ /path/to/the_project/
```
To build a package for S3 follow these steps.

```
cd ../
tar --exclude .git -czf "OpenStudio-server-$(git -C OpenStudio-server rev-parse --short=10 HEAD)-darwin.tar.gz" OpenStudio-server
```
#### Build OpenStudio-Server docker branch (Dan's variation)

Build a server package, export it to a staging location, and create a tar.gz.  The tar.gz file will be in the export dir
```
/path/to/ruby/bin/ruby ./bin/openstudio_meta  install_gems --export="~/openstudioServerExport" 
```

To build server for running tests
```
rm ./server/.bundle/config
/path/to/ruby/bin/ruby ./bin/openstudio_meta  install_gems --with_test_develop
```
## Build Pat Main Project

Install node, npm, bower, and gulp, and make sure they are in your path.

```
git clone https://github.com/NREL/OpenStudio-PAT.git
git checkout -t origin/benne-config-edits

npm install
bower install
gulp install-deps
npm run build
```

Start the Pat application in develop mode.

```
npm run start
```

