When copying the BBDStack content in Windows it can happen that _gradlew_ loses its execute bit, which it needs to run in Linux.

On your windows machine use: **git update-index --chmod=+x gradlew** and then commit the change to restore this.