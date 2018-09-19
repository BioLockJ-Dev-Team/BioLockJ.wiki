
#### 1. Download & unpack the tarball: [biolock_v1_0.tar.gz](https://github.com/msioda/BioLockJ/raw/master/dist/biolockj_v1.0.tar.gz)

        > tar -zxvf biolock_v1_0.tar.gz

#### 2. Verify the release contents

![alt text](https://github.com/msioda/BioLockJ/blob/master/resources/img/release_contents_v1.0.png "biolock_v1_0.tar.gz contents")

#### 3. Install the software [[Dependencies]] required by the modules you wish to include in your pipeline.

#### 4. Run BioLockJ install script 
* The **[install](https://github.com/msioda/BioLockJ/blob/master/install?raw=true)** script updates the $USER bash profile to call **[blj_config](https://github.com/msioda/BioLockJ/blob/master/script/blj_config?raw=true)**
* The installation script completes immediately since only 1 line is added to your bash profile.
* See **[[Commands]]** for a full description of **[blj_config](https://github.com/msioda/BioLockJ/blob/master/script/blj_config?raw=true)**

        > ./install
        >     Saved backup:  /users/msioda/.bash_profile~
        >     Saved profile:  /users/msioda/.bash_profile
        > BioLockJ installation complete!
