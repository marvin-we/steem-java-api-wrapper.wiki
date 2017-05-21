SteemJ comes with a common default configuration if you instantiate it which may not always fit your needs. This page describes which parameters can be changed and how the SteemJConfig works.

<a name="toc"/>

<b>TOC</b><br>
* [SteemJConfig Basics](#maven)<br> 
* [Configuration Examples](#maven)<br> 
  * [Steem Node Endpoint](#ivy)<br> 
  * [Timeout](#gradle)<br> 
  * [Date Time Pattern](#scala)<br>  
  * [Maximum Expiration Date](#groovy)<br> 
  * [Timezone](#download)<br> 
  * [Credentials](#download)<br> 
  * [Disable SSL Verification](#download)<br> 
  * [Private Keys](#download)<br> 
  * [Encoding Charset](#download)<br> 
* [System Properties](#download)<br> 
   * [Credentials](#download)<br> 
   * [Private Keys](#download)<br> 


# System Properties
SteemJ allows you to provide some sensitive data as system properties. 

## Credentials

steemj.api.username<br>
steemj.api.password<br>

## Private Keys

steemj.key.active <br>
steemj.key.posting<br>
steemj.key.owner<br>
steemj.key.memo<br>