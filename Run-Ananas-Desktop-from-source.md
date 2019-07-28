## Run runner from source

If you only need to execute job locally, put any value to filesToStage system property.
```shell
gradle :runner:run -DfilesToStage=mock.jar
```

If you want to execute job on Dataflow. 

1. build command line jar 
```
./build-cli.sh [JDK 8 HOME]
```

2. run runner with the created jar file as filesToStage system property
```shell
gradle :runner:run -DfilesToStage=[./cli/[created jar file]]
```

## Run UI from source

First install ui dependencies

```shell
cd ui
yarn install
```

### Run UI with gradle

```shell
gradle :ui:run
```

### Run UI with yarn

Package renderer
```shell
yarn webpack
```

Package main
```shell
yarn webpack-main
```

Run the application

```shell
webpack start
```


