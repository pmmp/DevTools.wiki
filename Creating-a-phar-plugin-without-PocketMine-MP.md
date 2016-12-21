You don't need PocketMine-MP to build phars - all you need is a properly compiled [DevTools.phar](https://jenkins.pmmp.io/job/PocketMine-MP%20DevTools/) or [ConsoleScript.php](https://github.com/pmmp/PocketMine-DevTools/blob/master/src/DevTools/ConsoleScript.php). These can be used on the command line to create phar archives.

##Example usage

`php -dphar.readonly=0 DevTools.phar --make="./plugin" --relative="./plugin/" --out "plugin.phar"`