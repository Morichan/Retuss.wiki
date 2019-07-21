# Simple

You should have Java11 or more, and Gradle5 or more.

```sh
git clone https://github.com/Morichan/Retuss.git
cd retuss
gradle build # Create build\libs\retuss-1.0.0-snapshot.jar
gradle run # or java -jar build\libs\retuss-1.0.0-snapshot.jar
```



# If You See BUILD FAILED

If you see BUILD FAILED when you run `gradle build` or `gradle run`, please add option `--stacktrace`

## CreateProcess error=740

If you see "要求された操作には管理者特権が必要です", please run PowerShell with admin and run `gradle build` or `gradle run`.



# Use Docker

Please Show [docker-images/retuss-docker at master · Morichan/docker-images](https://github.com/Morichan/docker-images/tree/master/retuss-docker)