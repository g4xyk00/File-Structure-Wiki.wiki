**.:**
LICENSE        bin                 lib                         tomcat_service_uninstall.bat
NOTICE         catalina_start.bat  logs                        webapps
RELEASE-NOTES  catalina_stop.bat   temp                        work
RUNNING.txt    conf                tomcat_service_install.bat

**./bin:**
bootstrap.jar                 configtest.bat  setclasspath.bat  tcnative-1.dll        tool-wrapper.sh
catalina-tasks.xml            configtest.sh   setclasspath.sh   tomcat-juli.jar       version.bat
catalina.bat                  daemon.sh       shutdown.bat      tomcat-native.tar.gz  version.sh
catalina.sh                   digest.bat      shutdown.sh       tomcat7.exe
commons-daemon-native.tar.gz  digest.sh       startup.bat       tomcat7w.exe
commons-daemon.jar            service.bat     startup.sh        tool-wrapper.bat

**./conf:**
Catalina         catalina.properties  logging.properties  tomcat-users.xml
catalina.policy  context.xml          server.xml          web.xml

**./conf/Catalina:**
localhost

**./conf/Catalina/localhost:**

**./lib:**
annotations-api.jar  ecj-4.4.jar    servlet-api.jar     tomcat-i18n-fr.jar     websocket-api.jar
catalina-ant.jar     el-api.jar     tomcat-api.jar      tomcat-i18n-ja.jar
catalina-ha.jar      jasper-el.jar  tomcat-coyote.jar   tomcat-jdbc.jar
catalina-tribes.jar  jasper.jar     tomcat-dbcp.jar     tomcat-util.jar
catalina.jar         jsp-api.jar    tomcat-i18n-es.jar  tomcat7-websocket.jar

**./logs:**
catalina.2018-07-02.log      localhost.2018-07-02.log             manager.2018-07-02.log
catalina.2018-07-03.log      localhost.2018-07-03.log             manager.2018-07-03.log
host-manager.2018-07-02.log  localhost_access_log.2018-07-02.txt
host-manager.2018-07-03.log  localhost_access_log.2018-07-03.txt

**./temp:**
safeToDelete.tmp

**./webapps:**
ROOT  docs  examples  host-manager  manager

**./webapps/ROOT:**
RELEASE-NOTES.txt  asf-logo.png   bg-nav-item.png  build.xml    tomcat-power.gif  tomcat.png
WEB-INF            bg-button.png  bg-nav.png       favicon.ico  tomcat.css        tomcat.svg
asf-logo-wide.gif  bg-middle.png  bg-upper.png     index.jsp    tomcat.gif

**./webapps/ROOT/WEB-INF:**
web.xml

**./webapps/docs:**
BUILDING.txt             default-servlet.html                 mbeans-descriptor-howto.html
RELEASE-NOTES.txt        deployer-howto.html                  monitoring.html
RUNNING.txt              developers.html                      proxy-howto.html
WEB-INF                  elapi                                realm-howto.html
aio.html                 extras.html                          security-howto.html
api                      funcspecs                            security-manager-howto.html
appdev                   html-manager-howto.html              servletapi
apr.html                 images                               setup.html
architecture             index.html                           ssi-howto.html
balancer-howto.html      introduction.html                    ssl-howto.html
building.html            jasper-howto.html                    tribes
cgi-howto.html           jdbc-pool.html                       virtual-hosting-howto.html
changelog.html           jndi-datasource-examples-howto.html  web-socket-howto.html
class-loader-howto.html  jndi-resources-howto.html            websocketapi
cluster-howto.html       jspapi                               windows-auth-howto.html
comments.html            logging.html                         windows-service-howto.html
config                   manager-howto.html
connectors.html          maven-jars.html

**./webapps/docs/WEB-INF:**
web.xml

**./webapps/docs/api:**
index.html

**./webapps/docs/appdev:**
build.xml.txt    index.html         introduction.html  sample       web.xml.txt
deployment.html  installation.html  processes.html     source.html

**./webapps/docs/appdev/sample:**
build.xml  docs  index.html  sample.war  src  web

**./webapps/docs/appdev/sample/docs:**
README.txt

**./webapps/docs/appdev/sample/src:**
mypackage

**./webapps/docs/appdev/sample/src/mypackage:**
Hello.java

**./webapps/docs/appdev/sample/web:**
WEB-INF  hello.jsp  images  index.html

**./webapps/docs/appdev/sample/web/WEB-INF:**
web.xml

**./webapps/docs/appdev/sample/web/images:**
tomcat.gif

**./webapps/docs/architecture:**
index.html  overview.html  requestProcess  requestProcess.html  startup  startup.html

**./webapps/docs/architecture/requestProcess:**
requestProcess.pdf  roseModel.mdl

**./webapps/docs/architecture/startup:**
serverStartup.pdf  serverStartup.txt

**./webapps/docs/config:**
ajp.html                   cluster-receiver.html  globalresources.html  realm.html
automatic-deployment.html  cluster-sender.html    host.html             resources.html
cluster-channel.html       cluster-valve.html     http.html             server.html
cluster-deployer.html      cluster.html           index.html            service.html
cluster-interceptor.html   context.html           jar-scanner.html      systemprops.html
cluster-listener.html      engine.html            listeners.html        valve.html
cluster-manager.html       executor.html          loader.html
cluster-membership.html    filter.html            manager.html

**./webapps/docs/elapi:**
index.html

**./webapps/docs/funcspecs:**
fs-admin-apps.html     fs-admin-opers.html  fs-jdbc-realm.html  fs-memory-realm.html  mbean-names.html
fs-admin-objects.html  fs-default.html      fs-jndi-realm.html  index.html

**./webapps/docs/images:**
add.gif       code.gif            design.gif  fix.gif      tomcat.gif  update.gif
asf-logo.gif  cors-flowchart.png  docs.gif    printer.gif  tomcat.svg  void.gif

**./webapps/docs/jspapi:**
index.html

**./webapps/docs/servletapi:**
index.html

**./webapps/docs/tribes:**
developers.html  interceptors.html  membership.html  status.html
faq.html         introduction.html  setup.html       transport.html

**./webapps/docs/websocketapi:**
index.html

**./webapps/examples:**
WEB-INF  index.html  jsp  servlets  websocket  websocket-deprecated

**./webapps/examples/WEB-INF:**
classes  jsp  jsp2  lib  tags  web.xml

**./webapps/examples/WEB-INF/classes:**
CookieExample.class         RequestHeaderExample.class  SessionExample.java  examples
CookieExample.java          RequestHeaderExample.java   async                filters
HelloWorldExample.class     RequestInfoExample.class    cal                  jsp2
HelloWorldExample.java      RequestInfoExample.java     chat                 listeners
LocalStrings.properties     RequestParamExample.class   checkbox             num
LocalStrings_en.properties  RequestParamExample.java    colors               sessions
LocalStrings_es.properties  ServletToJsp.class          compressionFilters   util
LocalStrings_fr.properties  ServletToJsp.java           dates                validators
LocalStrings_pt.properties  SessionExample.class        error                websocket

**./webapps/examples/WEB-INF/classes/async:**
'Async0$1.class'   Async1.java       Async3.java                       Stockticker.class
 Async0.class     'Async2$1.class'   AsyncStockServlet.class           Stockticker.java
 Async0.java       Async2.class      AsyncStockServlet.java
'Async1$1.class'   Async2.java      'Stockticker$Stock.class'
 Async1.class      Async3.class     'Stockticker$TickListener.class'

**./webapps/examples/WEB-INF/classes/cal:**
Entries.class  Entry.class  JspCalendar.class  TableBean.class
Entries.java   Entry.java   JspCalendar.java   TableBean.java

**./webapps/examples/WEB-INF/classes/chat:**
'ChatServlet$MessageSender.class'   ChatServlet.class   ChatServlet.java

**./webapps/examples/WEB-INF/classes/checkbox:**
CheckTest.class  CheckTest.java

**./webapps/examples/WEB-INF/classes/colors:**
ColorGameBean.class  ColorGameBean.java

**./webapps/examples/WEB-INF/classes/compressionFilters:**
CompressionFilter.class             CompressionResponseStream.class
CompressionFilter.java              CompressionResponseStream.java
CompressionFilterTestServlet.class  CompressionServletResponseWrapper.class
CompressionFilterTestServlet.java   CompressionServletResponseWrapper.java

**./webapps/examples/WEB-INF/classes/dates:**
JspCalendar.class  JspCalendar.java

**./webapps/examples/WEB-INF/classes/error:**
Smart.class  Smart.java

**./webapps/examples/WEB-INF/classes/examples:**
ExampleTagBase.class  FooTag.java            LogTag.class      ShowSource.java
ExampleTagBase.java   FooTagExtraInfo.class  LogTag.java       ValuesTag.class
FooTag.class          FooTagExtraInfo.java   ShowSource.class  ValuesTag.java

**./webapps/examples/WEB-INF/classes/filters:**
ExampleFilter.class  ExampleFilter.java

**./webapps/examples/WEB-INF/classes/jsp2:**
examples

**./webapps/examples/WEB-INF/classes/jsp2/examples:**
BookBean.class  FooBean.class  ValuesBean.class  el
BookBean.java   FooBean.java   ValuesBean.java   simpletag

**./webapps/examples/WEB-INF/classes/jsp2/examples/el:**
Functions.class  Functions.java

**./webapps/examples/WEB-INF/classes/jsp2/examples/simpletag:**
EchoAttributesTag.class  FindBookSimpleTag.java     RepeatSimpleTag.class   ShuffleSimpleTag.java
EchoAttributesTag.java   HelloWorldSimpleTag.class  RepeatSimpleTag.java    TileSimpleTag.class
FindBookSimpleTag.class  HelloWorldSimpleTag.java   ShuffleSimpleTag.class  TileSimpleTag.java

**./webapps/examples/WEB-INF/classes/listeners:**
ContextListener.class  ContextListener.java  SessionListener.class  SessionListener.java

**./webapps/examples/WEB-INF/classes/num:**
NumberGuessBean.class  NumberGuessBean.java

**./webapps/examples/WEB-INF/classes/sessions:**
DummyCart.class  DummyCart.java

**./webapps/examples/WEB-INF/classes/util:**
CookieFilter.class  CookieFilter.java  HTMLFilter.class  HTMLFilter.java

**./webapps/examples/WEB-INF/classes/validators:**
DebugValidator.class  DebugValidator.java

**./webapps/examples/WEB-INF/classes/websocket:**
ExamplesConfig.class  ExamplesConfig.java  chat  drawboard  echo  snake  tc7

**./webapps/examples/WEB-INF/classes/websocket/chat:**
ChatAnnotation.class  ChatAnnotation.java

**./webapps/examples/WEB-INF/classes/websocket/drawboard:**
'Client$1.class'                    'DrawboardEndpoint$1.class'    'Room$2.class'
 Client.class                       'DrawboardEndpoint$2.class'    'Room$MessageType.class'
 Client.java                        'DrawboardEndpoint$3$1.class'  'Room$Player.class'
'DrawMessage$ParseException.class'  'DrawboardEndpoint$3.class'     Room.class
 DrawMessage.class                   DrawboardEndpoint.class        Room.java
 DrawMessage.java                    DrawboardEndpoint.java         wsmessages
 DrawboardContextListener.class     'Room$1$1.class'
 DrawboardContextListener.java      'Room$1.class'

**./webapps/examples/WEB-INF/classes/websocket/drawboard/wsmessages:**
AbstractWebsocketMessage.class  BinaryWebsocketMessage.java  StringWebsocketMessage.class
AbstractWebsocketMessage.java   CloseWebsocketMessage.class  StringWebsocketMessage.java
BinaryWebsocketMessage.class    CloseWebsocketMessage.java

**./webapps/examples/WEB-INF/classes/websocket/echo:**
 EchoAnnotation.class  'EchoEndpoint$1.class'                    EchoEndpoint.class
 EchoAnnotation.java   'EchoEndpoint$EchoMessageHandler.class'   EchoEndpoint.java

**./webapps/examples/WEB-INF/classes/websocket/snake:**
 Direction.class     Location.class   Snake.java             'SnakeTimer$1.class'
 Direction.java      Location.java    SnakeAnnotation.class   SnakeTimer.class
'Location$1.class'   Snake.class      SnakeAnnotation.java    SnakeTimer.java

**./webapps/examples/WEB-INF/classes/websocket/tc7:**
chat  echo  snake

**./webapps/examples/WEB-INF/classes/websocket/tc7/chat:**
'ChatWebSocketServlet$1.class'                    ChatWebSocketServlet.class
'ChatWebSocketServlet$ChatMessageInbound.class'   ChatWebSocketServlet.java

**./webapps/examples/WEB-INF/classes/websocket/tc7/echo:**
'EchoMessage$EchoMessageInbound.class'  'EchoStream$1.class'                   EchoStream.java
 EchoMessage.class                      'EchoStream$EchoStreamInbound.class'
 EchoMessage.java                        EchoStream.class

**./webapps/examples/WEB-INF/classes/websocket/tc7/snake:**
 Direction.class     Location.java                   'SnakeWebSocketServlet$SnakeMessageInbound.class'
 Direction.java      Snake.class                      SnakeWebSocketServlet.class
'Location$1.class'   Snake.java                       SnakeWebSocketServlet.java
 Location.class     'SnakeWebSocketServlet$1.class'

**./webapps/examples/WEB-INF/jsp:**
applet  debug-taglib.tld  example-taglib.tld

**./webapps/examples/WEB-INF/jsp/applet:**
Clock2.java

**./webapps/examples/WEB-INF/jsp2:**
jsp2-example-taglib.tld

**./webapps/examples/WEB-INF/lib:**
jstl.jar  standard.jar

**./webapps/examples/WEB-INF/tags:**
displayProducts.tag  helloWorld.tag  panel.tag  xhtmlbasic.tag

**./webapps/examples/jsp:**
async  checkbox  error    include     jsptoserv  security   snp              tagplugin
cal    colors    forward  index.html  num        sessions   source.jsp       xml
chat   dates     images   jsp2        plugin     simpletag  source.jsp.html

**./webapps/examples/jsp/async:**
async1.jsp  async1.jsp.html  async3.jsp  async3.jsp.html  index.jsp  index.jsp.html

**./webapps/examples/jsp/cal:**
Entries.java.html  JspCalendar.java.html  cal1.jsp       cal2.jsp       calendar.html
Entry.java.html    TableBean.java.html    cal1.jsp.html  cal2.jsp.html  login.html

**./webapps/examples/jsp/chat:**
index.jsp  index.jsp.html  login.jsp  login.jsp.html  post.jsp  post.jsp.html

**./webapps/examples/jsp/checkbox:**
CheckTest.html  check.html  checkresult.jsp  checkresult.jsp.html  cresult.html

**./webapps/examples/jsp/colors:**
ColorGameBean.html  clr.html  colors.html  colrs.jsp  colrs.jsp.html

**./webapps/examples/jsp/dates:**
date.html  date.jsp  date.jsp.html

**./webapps/examples/jsp/error:**
er.html  err.jsp  err.jsp.html  error.html  errorpge.jsp  errorpge.jsp.html

**./webapps/examples/jsp/forward:**
forward.jsp  forward.jsp.html  fwd.html  one.jsp  one.jsp.html  two.html

**./webapps/examples/jsp/images:**
code.gif  execute.gif  read.gif  return.gif

**./webapps/examples/jsp/include:**
foo.html  foo.jsp  foo.jsp.html  inc.html  include.jsp  include.jsp.html

**./webapps/examples/jsp/jsp2:**
el  jspattribute  jspx  misc  simpletag  tagfiles

**./webapps/examples/jsp/jsp2/el:**
Functions.java.html    basic-arithmetic.jsp.html   composite.jsp       implicit-objects.html
ValuesBean.java.html   basic-comparisons.html      composite.jsp.html  implicit-objects.jsp
ValuesTag.java.html    basic-comparisons.jsp       functions.html      implicit-objects.jsp.html
basic-arithmetic.html  basic-comparisons.jsp.html  functions.jsp
basic-arithmetic.jsp   composite.html              functions.jsp.html

**./webapps/examples/jsp/jsp2/jspattribute:**
FooBean.java.html              TileSimpleTag.java.html  jspattribute.jsp.html  shuffle.jsp.html
HelloWorldSimpleTag.java.html  jspattribute.html        shuffle.html
ShuffleSimpleTag.java.html     jspattribute.jsp         shuffle.jsp

**./webapps/examples/jsp/jsp2/jspx:**
basic.html  basic.jspx.html  textRotate.html  textRotate.jspx
basic.jspx  svgexample.html  textRotate.jpg   textRotate.jspx.html

**./webapps/examples/jsp/jsp2/misc:**
EchoAttributesTag.java.html  config.html      dynamicattrs.html      prelude.jspf
coda.jspf                    config.jsp       dynamicattrs.jsp       prelude.jspf.html
coda.jspf.html               config.jsp.html  dynamicattrs.jsp.html

**./webapps/examples/jsp/jsp2/simpletag:**
BookBean.java.html             RepeatSimpleTag.java.html  hello.html      repeat.jsp
FindBookSimpleTag.java.html    book.html                  hello.jsp       repeat.jsp.html
Functions.java.html            book.jsp                   hello.jsp.html
HelloWorldSimpleTag.java.html  book.jsp.html              repeat.html

**./webapps/examples/jsp/jsp2/tagfiles:**
displayProducts.tag.html  hello.jsp.html       panel.jsp       products.html      xhtmlbasic.tag.html
hello.html                helloWorld.tag.html  panel.jsp.html  products.jsp
hello.jsp                 panel.html           panel.tag.html  products.jsp.html

**./webapps/examples/jsp/jsptoserv:**
ServletToJsp.java.html  hello.jsp  hello.jsp.html  jsptoservlet.jsp  jsptoservlet.jsp.html  jts.html

**./webapps/examples/jsp/num:**
numguess.html  numguess.jsp  numguess.jsp.html

**./webapps/examples/jsp/plugin:**
applet  plugin.html  plugin.jsp  plugin.jsp.html

**./webapps/examples/jsp/plugin/applet:**
Clock2.class  Clock2.java

**./webapps/examples/jsp/security:**
protected

**./webapps/examples/jsp/security/protected:**
error.jsp  error.jsp.html  index.jsp  index.jsp.html  login.jsp  login.jsp.html

**./webapps/examples/jsp/sessions:**
DummyCart.html  carts.html  carts.jsp  carts.jsp.html  crt.html

**./webapps/examples/jsp/simpletag:**
foo.html  foo.jsp  foo.jsp.html

**./webapps/examples/jsp/snp:**
snoop.html  snoop.jsp  snoop.jsp.html

**./webapps/examples/jsp/tagplugin:**
choose.html  choose.jsp.html  foreach.jsp       howto.html  if.jsp       notes.html
choose.jsp   foreach.html     foreach.jsp.html  if.html     if.jsp.html

**./webapps/examples/jsp/xml:**
xml.html  xml.jsp  xml.jsp.html

**./webapps/examples/servlets:**
cookies.html     images      reqheaders.html  reqparams.html
helloworld.html  index.html  reqinfo.html     sessions.html

**./webapps/examples/servlets/images:**
code.gif  execute.gif  return.gif

**./webapps/examples/websocket:**
chat.xhtml  drawboard.xhtml  echo.xhtml  index.xhtml  snake.xhtml

**./webapps/examples/websocket-deprecated:**
chat.html  echo.html  index.html  snake.html

**./webapps/host-manager:**
META-INF  WEB-INF  images  index.jsp  manager.xml

**./webapps/host-manager/META-INF:**
context.xml

**./webapps/host-manager/WEB-INF:**
jsp  web.xml

**./webapps/host-manager/WEB-INF/jsp:**
401.jsp  403.jsp  404.jsp

**./webapps/host-manager/images:**
add.gif  asf-logo.gif  code.gif  design.gif  docs.gif  fix.gif  tomcat.gif  update.gif  void.gif

**./webapps/manager:**
META-INF  WEB-INF  images  index.jsp  status.xsd  xform.xsl

**./webapps/manager/META-INF:**
context.xml

**./webapps/manager/WEB-INF:**
jsp  web.xml

**./webapps/manager/WEB-INF/jsp:**
401.jsp  403.jsp  404.jsp  sessionDetail.jsp  sessionsList.jsp

**./webapps/manager/images:**
add.gif  asf-logo.gif  code.gif  design.gif  docs.gif  fix.gif  tomcat.gif  update.gif  void.gif

**./work:**
Catalina

**./work/Catalina:**
localhost

**./work/Catalina/localhost:**
101  _  docs  examples  host-manager  manager

**./work/Catalina/localhost/101:**
org

**./work/Catalina/localhost/101/org:**
apache

**./work/Catalina/localhost/101/org/apache:**
jsp

**./work/Catalina/localhost/101/org/apache/jsp:**
get_jsp.class  get_jsp.java

**./work/Catalina/localhost/_:**
org

**./work/Catalina/localhost/_/org:**
apache

**./work/Catalina/localhost/_/org/apache:**
jsp

**./work/Catalina/localhost/_/org/apache/jsp:**
index_jsp.class  index_jsp.java

**./work/Catalina/localhost/docs:**

**./work/Catalina/localhost/examples:**

**./work/Catalina/localhost/host-manager:**

**./work/Catalina/localhost/manager:**
org

**./work/Catalina/localhost/manager/org:**
apache

**./work/Catalina/localhost/manager/org/apache:**
jsp

**./work/Catalina/localhost/manager/org/apache/jsp:**
WEB_002dINF  index_jsp.class  index_jsp.java

**./work/Catalina/localhost/manager/org/apache/jsp/WEB_002dINF:**
jsp

**./work/Catalina/localhost/manager/org/apache/jsp/WEB_002dINF/jsp:**
_401_jsp.class  _401_jsp.java  _403_jsp.class  _403_jsp.java