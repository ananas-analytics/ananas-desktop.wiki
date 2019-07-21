## Run runner from source

```shell
gradle :runner:run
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


