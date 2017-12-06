When copying the BBDStack content in Windows is can happen that _gradlew_ looses its execute bit, which it needs to run in Linux.

On your windows machine use: **git update-index --chmod=+x gradlew** and then commit the change to restore this.