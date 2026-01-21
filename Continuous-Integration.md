# Umsetzung Github Workflow
- Es wird nicht auf separaten Branches gearbeitet, sondern direkt auf die Main gepusht
- Github Workflow Datei wurde unter .github/workflows angelegt
- bei jedem push und pull request wird auf merge Konflikte geprüft und evtl. commits zurückgewiesen
- bei erfolgreichem push läuft mvn verify durch

# Code (.github/workflows/java-ci.yml)
```
name: Java CI with Maven

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]
  workflow_dispatch:

env:
  JDK_VERSION: '21'
  JDK_DIST: 'temurin'

jobs:
  build:
    name: Build and Test
    runs-on: ubuntu-latest

    steps:

      - name: Checkout
        uses: actions/checkout@v6

      - name: Set up JDK ${{ env.JDK_DIST }} version ${{ env.JDK_VERSION }} and Maven cache
        uses: actions/setup-java@v5
        with:
          java-version: ${{ env.JDK_VERSION }}
          distribution: ${{ env.JDK_DIST }}
          cache: 'maven'

      - name: Execute Maven goal verify
        run: ./mvnw --batch-mode verify
```