# Ethical-Hacker
ps aux | grep -i zap
root        7214 31.1 35.0 7043348 1392204 pts/0 Sl+  14:31   4:37 java -Xmx970m -jar /usr/share/zaproxy/zap-2.17.1.jar
root        9351  0.0  0.0   6568  2444 pts/1    S+   14:46   0:00 grep --color=auto -i zap
                                                                                                                                                                        
sudo pkill -f zap
                                                                                                                                                                        
sudo rm -f /root/.ZAP/.ZAP_D_LOCK
                                                                                                                                                                        
owasp-zap -cmd -quickurl http://192.168.230.167 -quickout /root/.ZAP/report.html
Found Java version 25.0.3
Available memory: 3881 MB
Using JVM args: -Xmx970m
WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::allocateMemory has been called by io.netty.util.internal.PlatformDependent0$2 (file:/root/.ZAP/plugin/network-beta-0.34.0.zap)
WARNING: Please consider reporting this to the maintainers of class io.netty.util.internal.PlatformDependent0$2
WARNING: sun.misc.Unsafe::allocateMemory will be removed in a future release
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by com.oracle.truffle.polyglot.JDKSupport in an unnamed module (file:/root/.ZAP/addOnData/graaljs/0.14.0/libs/truffle-api-25.0.2.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

Writing results to /root/.ZAP/report.html
