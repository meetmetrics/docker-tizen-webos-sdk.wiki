Welcome to the docker-tizen-webos-sdk wiki!

## Build & Run Docker Container

```bash
# build
docker build -t tu_tizen_docker:TZ4.6 .
# run with shell
docker run -it --rm -v /home/developer tu_tizen_docker:TZ4.6
# check images
docker images
REPOSITORY              TAG          IMAGE ID       CREATED          SIZE
tu_tizen_docker         TZ4.6        aba5b9808a97   21 minutes ago   1.64GB
tu_tizen_docker         Dockerfile   785ed4ba5706   2 days ago       1.58GB
```

## Build our project

```json
    "build": "ng build --optimization=false --outputHashing=none",
    "build:staging": "ng build --configuration staging --optimization=false --outputHashing=none",
    "build:prod": "ng build --configuration production --optimization=false --outputHashing=none",
    "tizen:package": "cd dist/mm-tv-player && tizen build-web && tizen package -t wgt -- .buildResult/",
    "build:wrap:tizen": "npm run build && npm run tizen:package && cp sssp_config.xml dist/mm-tv-player/.buildResult/",
    "build:staging:wrap:tizen": "npm run build:staging && npm run tizen:package && cp sssp_config.xml dist/mm-tv-player/.buildResult/",
    "build:prod:wrap:tizen": "npm run build:prod && npm run tizen:package && cp sssp_config.xml dist/mm-tv-player/.buildResult/",
    "tizen:run:5.5": "cd dist/mm-tv-player && tizen install -- .buildResult -n MeetMetricsTvPlayer.wgt -t T-samsung-5.5-x86 && tizen run -p ZJ7cdxNYvQ.Spectroo -t T-samsung-5.5-x86",
    "tizen:run:6.0": "cd dist/mm-tv-player && tizen install -- .buildResult -n MeetMetricsTvPlayer.wgt -t T-samsung-6.0-x86 && tizen run -p ZJ7cdxNYvQ.Spectroo -t T-samsung-6.0-x86",
    "tizen:run:6.5": "cd dist/mm-tv-player && tizen install -- .buildResult -n MeetMetricsTvPlayer.wgt -t T-samsung-6.5-x86 && tizen run -p ZJ7cdxNYvQ.Spectroo -t T-samsung-6.5-x86",
    "test": "ng test",
```

## Tizen CLI Info

https://docs.tizen.org/application/tizen-studio/tizen-core/tizen-core-cli/

```bash
tizen list web-project
```

## Install TV extensions

https://medium.com/mobile-application-security-testing-with-nowsecure/how-to-install-tizen-studio-with-cli-207386dc1f82

```bash

su - developer

./tizen-studio/package-manager/package-manager-cli.bin show-pkgs
developer@542701adbd65:~$ ./tizen-studio/package-manager/package-manager-cli.bin show-pkgs
Display installed packages' information
Package Manager (0.5.36)

Status	Package Name                            	Package Version	Component Name
------------------------------------------------------------------------------------------------------------------------
ni   	MOBILE-6.5                              	0.0.8          	6.5 Mobile
ni   	MOBILE-6.5-Emulator                     	0.0.8          	Emulator
ni   	MOBILE-6.5-NativeAppDevelopment         	0.0.8          	Native app. development (IDE)
ni   	MOBILE-6.5-WebAppDevelopment            	0.0.8          	Web app. development (IDE)

ni   	cert-add-on                             	2.0.61         	Samsung Certificate Extension
ni   	tizen-wearable-extension                	1.5.0          	Samsung Wearable Extension
ni   	TV-SAMSUNG-Extension-Tools              	6.5.2          	TV Extensions Tools
ni   	TV-SAMSUNG-Extension-Resources          	6.5.2          	Web app. tools
```

```bash
cd tizen-studio/package-manager
./package-manager-cli.bin extra --list
Package Manager (0.5.36)
Preparing...
Validating...

Index        : 3
Name         : Samsung Tizen TV SDK
Repository   : https://sdf.samsungcloudcdn.com/Public/smart_tv_sdk/releases/samsung_tizen_studio_tv_sdk/stv_ext_public/TV
Default      : true
Activate     : true

# Activate is true
# if not false, activate it like this

./package-manager-cli.bin extra <index number from the extra --list command> -r <repository from the extra --list command> --activate

# sample code
./package-manager-cli.bin extra 3 -r https://sdf.samsungcloudcdn.com/Public/smart_tv_sdk/releases/samsung_tizen_studio_tv_sdk/stv_ext_public/TV --activate
```

```bash
# check if certificate extension is installed and activated


./package-manager-cli.bin extra --list
Package Manager (0.5.36)
Preparing...
Validating...
Index        : 1
Name         : Samsung Certificate Extension
Repository   : https://download.tizen.org/sdk/extensions/tizen-certificate-extension_2.0.61.zip
Default      : true
Activate     : true

# if false, activate it like this:
/package-manager-cli.bin extra <index number of the certificate from the extra --list command> -r <repository from the extra --list command> --activate

# example
./package-manager-cli.bin extra 1 -r https://developer.samsung.com/sdk-manager/repository/tizen-certificate-extension_2.0.54.zip --activate

# now re=run and you will see tv packages
./package-manager-cli.bin show-pkgs

# install the packages
./package-manager-cli.bin install --accept-license --no-java-check TV-SAMSUNG-Public TV-SAMSUNG-Public-Emulator TV-SAMSUNG-Public-WebAppDevelopment TV-SAMSUNG-Extension-Tools TV-SAMSUNG-Extension-Resources

```

```bash
developer@542701adbd65:~/tizen-studio/package-manager$ ./package-manager-cli.bin show-pkgs | grep -i tv
ni   	TV-SAMSUNG-Public                       	6.5.2          	TV Extensions-6.5
ni   	TV-SAMSUNG-Public-Emulator              	6.5.2          	Emulator
ni   	TV-SAMSUNG-Public-WebAppDevelopment     	6.5.2          	Web app. development
ni   	TV-SAMSUNG-Extension-Tools              	6.5.2          	TV Extensions Tools
ni   	TV-SAMSUNG-Extension-Resources          	6.5.2          	Web app. tools
```
![medium-tizen-cli-install-tv-packages](https://user-images.githubusercontent.com/8016748/195607558-e16c3e74-1287-4485-b549-4862e8fba4a7.png)
