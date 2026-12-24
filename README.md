name: Compilar mod
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Descomprimir el proyecto
        run: if ls *.zip >/dev/null 2>&1; then unzip -o -q '*.zip'; fi
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.12'
      - run: gradle build --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: fpsturbo-jar
          path: build/libs/*.jar
