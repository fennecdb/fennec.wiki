### Requirements
* JDK 8
* WiredTiger 3.1.0 ([repo](https://github.com/wiredtiger/wiredtiger))
* Gradle


### Step 1 | WiredTiger Installation

1. Clone the repository
    ```
    git clone https://github.com/wiredtiger/wiredtiger
    cd wiredtiger/
    git checkout 81305b4ade4b92bde247931334c99c32fb148c44
    ```
2. Install additional build requirements (apt for Ubuntu/Debian)
    ```
    sudo apt install -y autoconf automake libtool swig build-essential
    ```

3. Build the library
    ```
    sh autogen.sh
    ./configure -enable-java
    make
    make install
    ```
4. Merge to common directory
    ```
    cp /usr/local/lib/libwiredtiger* /usr/local/share/java/wiredtiger-3.1.0/
    ```
__OR__ alternatively use the script at `scripts/install_wt.sh` doing the steps above all at once.

### Step 2 | Fennec Installation

1. Clone the repository
    ```
    git clone https://github.com/fennecdb/fennec
    cd fennec/
    ```
2. [Optional] Test the current build (should finish with `BUILD SUCCESSFUL`)
    ```
    ./gradlew build 
    ```
3. Build fennec's _fat_ jar
    ```
    ./gradlew shadowJar
    ```
4. Move to proper installation directory
    ```
    sudo mkdir /etc/fennec
    sudo chown -R `whoami` /etc/fennec
    mv build/libs/fennec.jar /etc/fennec
    mv deps/* /etc/fennec/deps/
    ```
    
__OR__ alternatively use the script at `scripts/install_fe.sh` doing the steps above all at once.
