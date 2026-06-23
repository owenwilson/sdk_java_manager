# sdk manager

---

## Install sdk

- Please execute the following steps

```sh
sudo dnf install curl zip unzip
```

```sh
curl -s "https://get.sdkman.io" | bash
```

```sh
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

```sh
sdk version
```

---

## Install java
 
> Java 17 LTS

> Java 21 LTS

> Java 11 LTS

> Java 8

```sh
sdk install java 17.0.11-tem 
sdk install java 21.0.3-tem  
sdk install java 11.0.24-tem 
sdk install java 8.0.422-tem
```

## User version sdk

- execute sdk use

```sh
sdk use java 11.0.24-tem
```
