# Quick change JDK in terminal

Create a script to export changed openjdk named **jdk8_refresh.sh**:
```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$PATH:$JAVA_HOME
```

Create an aliases in .bash_aliases:
```
alias ch_jdk='sudo update-alternatives --config java'_
alias jdk8_refresh='source /home/<username>/scripts/openjdk/jdk8_refresh.sh'
```

To change openjdk version:
in the terminal execute the command:
```
sudo update-alternatives --config java
```
and then
```
./jdk8_refresh.sh
```

# Generate encoded Base64 Header for Basic Authorization in Linux:
```
echo -n <username>:<password> | base64
```
Example:
```
echo -n user:aa6dda75-e259-47c3-b01d-7bd417ceb34f | base64
```

# Generate encoded SHA256 hash in Linux:
```
echo -n <password> | sha256sum
```
