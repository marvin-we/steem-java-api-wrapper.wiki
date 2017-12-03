The central entry point to work with the API methods shown below is a `SteemJ` instance.

You can simply configure and create an instance like this.

```JAVA
SteemJConfig myConfig = SteemJConfig.getInstance();
myConfig.setDefaultAccount(new AccountName("steemj"));

try {
   // SteemJ will automatically pick up the configuration made above.
   SteemJ steemJ = new SteemJ();
   [...]
```

Please notice that a person running a node can activate or deactive specific plugins depending on hardware resources or personal needs. All API methods shown in this article are supported by SteemJ, but will only work if the plugins are enabled for the node you are connected to.

You can check which plugins are enabled by a node by connected `SteemJ` against it and executing the `getApiByName` method.

```JAVA
Integer apiNumber = steemJ.getApiByName("follow_api");
```

The code above will try to get the API id for the follow_api. If the `follow_plugin` is disabled, the `apiNumber` object will be `null`, otherwise the API id is returned.

<a name="toc"/>

<b>TOC</b><br>

* [Latest APIs](#latest)
  * [Network Broadcast API](#networkBroadcastAPI)
  * [Market History API](#marketHistoryAPI)
  * [Follow API](#followAPI)
  * [Network Broadcast API](#networkBroadcastAPI)
* [Legacy APIs](#legacy)
  * [Login API](#loginAPI)

<a name="latest" />

# Latest APIs
The APIs shown in the chapters below are currently offered and supported by the official Steem-Endpoint ([https://api.steemit.com](https://api.steemit.com)).

[Back to TOC](#toc)

<a name="databaseAPI" />

## Database API

Will be documented soon ...

[Back to Database-API TOC](#databaseToc) | [Back to TOC](#toc)

<a name="marketHistoryAPI" />

## Market History API
The <i>market_history_api</i> covers all api calls related to the internal Steem market.

<a name="historyMarketToc"/>

<b>Market-History-API TOC</b><br>
* [getTicker](#getTicker)
* [getVolume](#getVolume)
* [getOrderBook](#getOrderBook)
* [getTradeHistory](#getTradeHistory)
* [getRecentTrades](#getRecentTrades)
* [getMarketHistory](#getMarketHistory)
* [getMarketHistoryBuckets](#getMarketHistoryBuckets)

<a name="getTicker" />

### getTicker
Use this method to receive statistic values of the internal SBD:STEEM market for the last 24 hours.  

As this method does not require parameters, the call is quite simply.

```JAVA
MarketTicker marketTicker = steemJ.getTicker();
```

The call above returns a `MarketTicker` object providing information about the:

* Latest price
* Highest price
* Lowest price
* Steem volume,
* SBD volume,
* Change in percent

For the last 24 hours.

[Back to Market-History-API TOC](#historyMarketToc) | [Back to TOC](#toc)

<a name="getVolume" />

### getVolume
Use this method to get the SBD and Steem volume that has been traded in the past 24 hours at the internal SBD:STEEM market 

```JAVA
MarketVolume marketVolume = steemJ.getVolume();
```

As shown above the method has no parameter too and also the returned volumes are equal to the one returned by the [getTicker](#getTicker) method. The only difference is that the [getTicker](#getTicker) method returns price information in addition.

[Back to Market-History-API TOC](#historyMarketToc) | [Back to TOC](#toc)

<a name="getOrderBook" />

### getOrderBook
Use this method to receive the current order book of the internal SBD:STEEM market.

The method has one parameter (the `limit`) which is used to define the maximum number of asks and bids that should be returned. Please notice that the maximum number of asks/bids is `500` - If you define a limit greater this value an Exception will be thrown.

```JAVA
OrderBook orderBook = steemJ.getOrderBook((short) 50);
```

The call above will return the next `50` active asks and bids.

[Back to Market-History-API TOC](#historyMarketToc) | [Back to TOC](#toc)

<a name="getTradeHistory" />

### getTradeHistory
Use this method to get the trade history of the internal SBD:STEEM market between the defined <code>start</code> and <code>end</code> time.

The method requires three parameters in total: The `start` date, the `end` date and the maximum number of trades to be returned. Please notice that the maximum number of entries is limitted to `1000` entries. If more values requested an exception will be thrown.

```JAVA
List<MarketTrade> marketTrades = steemJ.getTradeHistory(new TimePointSec("2016-08-08T12:24:17"), new TimePointSec(System.currentTimeMillis()), (short) 10);
```

The call above will return the `10` latest trades fulfilled between the `2016-08-08T12:24:17` and `now`.

[Back to Market-History-API TOC](#historyMarketToc) | [Back to TOC](#toc)

<a name="getRecentTrades" />

### getRecentTrades
Use this method to request the most recent trades for the internal SBD:STEEM market. The number of results is limited by the <code>limit</code> parameter. Please notice that the maximum number of recent trades is `500` - If a limit greater than this value is used, an Exception will be thrown.

```JAVA
List<MarketTrade> marketTrades = steemJ.getRecentTrades((short) 10);
```

The call above will return the latest '10' fulfilled transactions.

[Back to Market-History-API TOC](#historyMarketToc) | [Back to TOC](#toc)

<a name="getMarketHistory" />

### getMarketHistory
Use this method to receive the market history for the internal SBD:STEEM market.

```JAVA
List<Bucket> marketHistory = MarketHistoryApi.getMarketHistory(3600, new TimePointSec("2017-08-08T12:24:17"), new TimePointSec(System.currentTimeMillis()));
```

The method above will request the market history between the `2017-08-08T12:24:17` and `now` while the result is splitted into buckets. Each bucket represents a timespan of `3600`.

Please notice that the node needs to support the requested bucket timespan. It is possible to request the available timespans using the [getMarketHistoryBuckets](#getMarketHistoryBuckets) method.

Each bucket entry provides detailed information about the market situation for the timespan tracked by this bucket. A bucket consists of the:

* Bucket size,
* Bucket id,
* SBD close value,
* STEEM close value,
* SBD open value,
* STEEM open value,
* SBD volume,
* STEEM volume,
* SBD high,
* STEEM high,
* SBD low,
* STEEM low

While those values are associated with the timespan tracked by the bucket.

[Back to Market-History-API TOC](#historyMarketToc) | [Back to TOC](#toc)

<a name="getMarketHistoryBuckets" />

### getMarketHistoryBuckets
Use this method to receive the bucket seconds being tracked by the node.

```JAVA
List<Integer> marketHistoryBuckets = steemJ.getMarketHistoryBuckets();
```

The result of this method is a list of available timespans tracked by the node. An example response could be `{15,60,300,3600,86400}` which means the node tracks buckets for a 15, 60, 300, 3600 and 86400 second timespan.

[Back to Market-History-API TOC](#historyMarketToc) | [Back to TOC](#toc)

## Account by key

## History API

<a name="followAPI" />

## Follow API
The <i>follow_api</i> covers all api calls related to blogs, feeds, and followers.

<a name="followToc"/>

<b>Follow-API TOC</b><br>
* [getFollowers](#getFollowers)
* [getFollowing](#getFollowing)
* [getFollowCount](#getFollowCount)
* [getBlogEntries](#getBlogEntries)
* [getBlog](#getBlog)
* [getFeedEntries](#getFeedEntries)
* [getFeed](#getFeed)
* [getAccountReputations](#getAccountReputations)
* [getRebloggedBy](#getRebloggedBy)
* [getBlogAuthors](#getBlogAuthors)


<a name="getFollowers" />

### getFollowers
Use this method to get a list of account names which the <code>following</code> account is followed by.

Steem offers some filter creteria for this method. As usual, Steem allows to limit the number of results using the <code>limit</code> parameter. Beside that it is also possible to differ between <b>mute</b>s and <b>follow</b>s using the  <code>type</code> parameter. The last filter option is the <code>startFollower</code> parameter which can be used to only receive accounts that the <code>following</code> account followed or muted after he or she followed or muted the <code>startFollower</code> account.

```JAVA
List<FollowApiObject> followers = steemJ.getFollowers(new AccountName("dez1337"),
                new AccountName("good-karma"), FollowType.BLOG, (short) 10);
```

The sample above will return up to 10 account names <i>dez1337</i> is followed by (<code>FollowType.Blog</code>) since <i>good-karma</i> has followed <i>dez1337</i>.

```JAVA
List<FollowApiObject> followers = steemJ.getFollowers(new AccountName("dez1337"),
                new AccountName(""), FollowType.BLOG, (short) 10);
```

The sample above will return up to 10 account names <i>dez1337</i> is followed by.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="getFollowing" />

### getFollowing
Use this method to get a list of account names which the <code>follower</code> account follows. 

Steem offers some filter creteria for this method. As usual, Steem allows to limit the number of results using the <code>limit</code> parameter. Beside that it is also possible to differ between <b>mute</b>s and <b>follow</b>s using the  <code>type</code> parameter. The last filter option is the <code>startFollowing</code> parameter which can be used to only receive accounts that the <code>follower</code> account followed or muted after he or she followed or muted the <code>startFollowing</code> account.

```JAVA
List<FollowApiObject> following = steemJ.getFollowing(new AccountName("dez1337"),
                new AccountName("good-karma"), FollowType.BLOG, (short) 10);
```

The sample above will return up to 10 account names <i>dez1337</i> has followed (<code>FollowType.Blog</code>) after he followed <i>good-karma</i>.

```JAVA
List<FollowApiObject> following = steemJ.getFollowing(new AccountName("dez1337"),
                new AccountName(""), FollowType.BLOG, (short) 10);
```

The sample above will return up to 10 account names <i>dez1337</i> is following.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="getFollowCount" />

### getFollowCount
Use this method to get the amount of accounts following the given <code>account</code> and the number of accounts this <code>account</code> follows.

```JAVA
FollowCountApiObject followCount = steemJ.getFollowCount(new AccountName("dez1337"));
```
The sample call above will return the number of accounts following <i>dez1337</i> and the number of accounts <i>dez1337</i> is following.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="getBlogEntries" />

### getBlogEntries
Use this method to get the blog entries of the given <code>author</code> based on the given coniditions.

Each blog entry of an <code>author</code> (resteemed or posted on his/her own) has an <code>entryId</code>, while the <code>entryId</code> starts with 0 for the first blog entry and is increment by 1 for each resteem or post of the <code>author</code>.

Steem allows to use the <code>entryId</code> as a search criteria: The first entry of the returned list is the blog entry with the given <code>entryId</code>. Beside that, the <code>limit</code> can be used to limit the number of results.

```JAVA
List<BlogEntry> blogEntries = steemJ.getBlogEntries(new AccountName("dez1337"), 5, (short) 2);
```

So if the method is called with <code>entryId</code> set to 5 and the <code>limit</code> is set to 2, the returned list will contain 2 entries: The first one is the blog entry with <code>entryId</code> of 5, the second one has the <code>entryId</code> 4.

If the <code>entryId</code> is set to 0, the first returned item will be the latest blog entry of the given <code>author</code>.

```JAVA
List<BlogEntry> blogEntries = steemJ.getBlogEntries(new AccountName("dez1337"), 0, (short) 2);
```

So if a user has 50 blog entries and this method is called with an <code>entryId</code> set to 0 and a <code>limit</code> of 2, the returned list will contain the blog entries with the <code>entryId</code>s 50 and 49.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="getBlog" />

### getBlog
This method is like the <a name="getBlogEntries">getBlogEntries</a> method, but instead of the <code>author</code> and the <code>permlink</code>, it contains the whole content of the post.

```JAVA
List<CommentBlogEntry> blog = steemJ.getBlog(new AccountName("dez1337"), 0, (short) 10);
```

The sample above returns the last 10 blog entries of <i>dez1337</i> blog.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="getFeedEntries" />

### getFeedEntries
This method is like the <a name="getBlogEntries">getBlogEntries</a> method, but instead of returning blog entries, the <code>getFeedEntries</code> method returns the feed of the given <code>account</code>.

```JAVA
List<FeedEntry> feedEntries = steemJ.getFeedEntries(new AccountName("dez1337"), 0, (short) 100);
```

So that the sample above returns the latest 100 posts of <i>dez1337</i>s feed.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="getFeed" />

### getFeed
This method is like the <a name="getBlog">getBlog</a> method, but instead of returning a blog, the method will return the feed of the given <code>account</code>.

```JAVA
List<CommentFeedEntry> feed = steemJ.getFeed(new AccountName("dez1337"), 0, (short) 100);
```

So that the sample above returns the latest 100 posts of <i>dez1337</i>s feed including the whole content of each post.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="getAccountReputations" />

### getAccountReputations
This next method can be used to get the reputation for one or more accounts. 

The method requires an account name pattern and the number of results Steem should return.

```JAVA
List<AccountReputation> accountReputations = steemJ
                .getAccountReputations(new AccountName("dez1337"), 0);
```

The method returns an account name that matches the most with the given account name pattern and the reputation of this account. The sample above would return the reputation from <i>dez1337</i>, because this account has a 100% match with the given account name pattern "dez1337".

```JAVA
List<AccountReputation> accountReputations = steemJ
                .getAccountReputations(new AccountName("dez1337"), 1);
```

This sample would return the reputation for <i>dez1337</i>, but also add a second account <i>dez243</i> to the result, because <i>dez243</i> is the account that has the second most accordance with the given account name pattern.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="getRebloggedBy" />

### getRebloggedBy
Use this method to find out, which user have resteemed a specific post.

The method requires the author of the post and its permanent link, so a method call could look like this:

```JAVA
List<AccountName> accountNames = steemJ.getRebloggedBy(new AccountName("dez1337"),
                "steemj-v0-2-6-has-been-released-update-11");
```

The result of this call is a list of account names which have resteemed the given post.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="getBlogAuthors" />

### getBlogAuthors
Use this method to find out, how many blog entries of which authors have been published by an account.

The method only requires an account name of the blog owner to analzse, so a method call could look like this.

```JAVA
List<PostsPerAuthorPair> blogAuthors = steemJ.getBlogAuthors(new AccountName("dez1337"));
```

And would return a list of pairs, while earch pair consists of an author name and the number of blog entries that <i>dez1337</i> has resteemed from this author. 

```
ausbitbank: 1
good-karma: 3
...
```

In this case two pairs have been returned, providing the information that <i>dez1337</i> has currently resteemed one post from <i>ausbitsbank</i> in his blog history, and three posts from <i>good-karma</i>.

[Back to Follow-API TOC](#followToc) | [Back to TOC](#toc)

<a name="networkBroadcastAPI" />

## Network Broadcast API
The <i>network_broadcast_api</i> is used to broadcast transactions and blocks to the Steem Blockchain.

<a name="networkBroadcastApiToc"/>

<b>Network-Broadcast-API TOC</b><br>
* [broadcastTransaction](#broadcastTransaction)
* [broadcastTransactionSynchronous](#broadcastTransactionSynchronous)
* [broadcastBlock](#broadcastBlock)


<a name="broadcastTransaction" />

### broadcastTransaction
Broadcast a transaction on the Steem blockchain. This method will validate the transaction and return immediately. Please notice that this does not mean that the operation has been accepted and has been processed. If you want to make sure that this is the case use the [broadcastTransactionSynchronous](#broadcastTransactionSynchronous) method.
	 
```JAVA
ArrayList<AccountName> requiredPostingAuths = new ArrayList<>();
requiredPostingAuths.add(BaseTransactionalIT.STEEMJ_ACCOUNT_NAME);

String id = "follow";
String json = (new FollowOperation(BaseTransactionalIT.STEEMJ_ACCOUNT_NAME,
BaseTransactionalIT.DEZ_ACCOUNT_NAME, Arrays.asList(FollowType.BLOG))).toJson();

CustomJsonOperation customJsonOperation = new CustomJsonOperation(null, requiredPostingAuths, id, json);

ArrayList<Operation> operations = new ArrayList<>();
operations.add(customJsonOperation);

DynamicGlobalProperty globalProperties = steemJ.getDynamicGlobalProperties();

signedTransaction = new SignedTransaction(globalProperties.getHeadBlockId(), operations, null);

signedTransaction.sign();

steemJ.broadcastTransaction(signedTransaction);
```

The sample above creates a <i>follow</i> operation and broadcasts this operation to the Blockchain.

[Back to Network-Broadcast-API TOC](#networkBroadcastApiToc) | [Back to TOC](#toc)

<a name="broadcastTransactionSynchronous" />

### broadcastTransactionSynchronous
Use this method to authenticate to the RPC server by providing a <code>username</code> and a <code>password</code>.

When setting up a Steem Node the operator has the possibility to protect specific APIs with a user name and a password. Requests to secured API-Endpoints require a login before being accessed. This can be achieved by using this method.
	 
```JAVA

[...]
CustomJsonOperation customJsonOperation = new CustomJsonOperation(null, requiredPostingAuths, id, json);
[...]

BroadcastTransactionSynchronousReturn result = steemJ.broadcastTransactionSynchronous(signedTransaction);
```

The sample above creates the same <i>follow</i> operation as the [broadcastTransaction](#broadcastTransaction) sample, but this time we receive a <code>result</code>. The result provides the following information:
* id
* blockNum
* trxNum
* expired

[Back to Network-Broadcast-API TOC](#networkBroadcastApiToc) | [Back to TOC](#toc)

<a name="broadcastBlock" />

### broadcastBlock
Use this method to broadcast a whole block.

Will be documented soon...

[Back to Network-Broadcast-API TOC](#networkBroadcastApiToc) | [Back to TOC](#toc)

<a name="legacy" />

# Legacy APIs
The APIs shown in the chapters below are not offered by default - There may be chance that the node you are connected to still offers those methods.

[Back to TOC](#toc)

<a name="loginAPI" />

## Login API
The <i>login_api</i> provides a small collection of methods to authenticate against a node and to get some information about the node configuration.

<a name="loginToc"/>

<b>Login-API TOC</b><br>
* [login](#login)
* [getApiByName](#getApiByName)
* [getVersion](#getVersion)

<a name="login" />

### login
Use this method to authenticate to the RPC server by providing a <code>username</code> and a <code>password</code>.

When setting up a Steem Node the operator has the possibility to protect specific APIs with a user name and a password. Requests to secured API-Endpoints require a login before being accessed. This can be achieved by using this method.
	 
```JAVA
steemJ.login(new AccountName("gilligan"), "s.s.minnow");
```

The sample shown above will return <code>true</code> if node is not protected at all or if the user <code>gilligan</code> with the password <code>s.s.minnow</code> has been added in the node configuration. If the node is protected, but <code>gilligan</code> used the wrong password the method will return false. 

[Back to Login-API TOC](#loginToc) | [Back to TOC](#toc)

<a name="getApiByName" />

### getApiByName
Use this method to receive the ID of an API or <code>null</code> if an API with the <code>apiName</code> does not exist or is disabled.

```JAVA
steemJ.getApiByName("database_api")
```

The sample above would return 1 as the <code>database_api</code> exists, is enabled and has the ID 1. 

```JAVA
steemJ.getApiByName("steemj-super-api");
```

The second sample will return null, as the <code>steemj-super-api</code> does not exist.

[Back to Login-API TOC](#loginToc) | [Back to TOC](#toc)

<a name="getVersion" />

### getVersion
Use this method to get detailed information about the Steem version of the node SteemJ is connected to.

```JAVA
SteemVersionInfo version = steemJ.getVersion();
```

The <code>version</code> object now contains the following information:
* blockchainVersion
* steemRevision
* fcRevision

The <code>blockchainVersion</code> shows which Steem Version is currently running (e.g. HF 19), while the both other values are the latest GIT commit the Steem version is based on. The <code>steemRevision</code> shows the GIT Commit ID for the Steem project, the <code>fcRevision</code> shows the latest commit of the FC project.

[Back to Login-API TOC](#loginToc) | [Back to TOC](#toc)

## Block Info 

## Block statistics