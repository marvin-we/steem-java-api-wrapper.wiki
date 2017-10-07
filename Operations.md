<b>Attention:</b> <i> The method shown below have been introduced with SteemJ version 0.4.0 and will not be available in older versions. </i>

# Introduction
All activities that change data on the blockchain, e.g. voting, posting or transfering, require a complex process to be fulfilled. To write data on the blockchain so called `Operations` are needed which are grouped in `Transactions`, signed by your `privateKey` and then `broadcasted` to a Steem Node.

SteemJ version 0.4.0 implements the mechanism known from the Steem CLI Wallet to simplfy the usage of Operations. This article shows and describes the currently available methods and provides some usefull snippets. If the operations shown here do not fullfil your requirements you can still create and broadcast your own operations like it has been done in older versions of SteemJ. Additional information can also be find in the [How to perform Operations](https://github.com/marvin-we/steem-java-api-wrapper/wiki/How-to-perform-operations) article of this Wiki. 

# Prerequisites
To use the simplified `Operation` calls you need to configure a default account in SteemJ.

```Java
SteemJConfig myConfig = SteemJConfig.getInstance();
myConfig.setDefaultAccount(new AccountName("yourAccountName"));
```

And provide the private posting key of this account.

```Java
List<ImmutablePair<PrivateKeyType, String>> privateKeys = new ArrayList<>();
privateKeys.add(new ImmutablePair<>(PrivateKeyType.POSTING, "YOURPRIVATEPOSTINGKEY"));
[... Add more keys if needed ... ]

myConfig.getPrivateKeyStorage().addAccount(myConfig.getDefaultAccount(), privateKeys);
```

Now you can use the methods described below.

<a name="toc"/>

<b>TOC</b><br>
* [Vote For A Post Or A Comment](#vote)
* [Cancel Your Vote](#cancelVote)
* [Follow Someone](#follow)
* [Unfollow Someone](#unFollow)
* [Create A Post](#post)
* [Create A Comment](#comment)
* [Update A Post](#updatePost)
* [Update A Comment](#updateComment)
* [Delete A Post Or A Comment](#delete)

<a name="vote" />

## Vote For A Post Or A Comment

[Back to TOC](#toc)

<a name="cancelVote" />

## Cancel Your Vote

[Back to TOC](#toc)

<a name="follow" />

## Follow Someone

[Back to TOC](#toc)

<a name="unFollow" />

## Unfollow Someone

[Back to TOC](#toc)

<a name="post" />

## Create A Post

[Back to TOC](#toc)

<a name="comment" />

## Create A Comment

[Back to TOC](#toc)

<a name="updatePost" />

## Update A Post

[Back to TOC](#toc)

<a name="updateComment" />

## Update A Comment

[Back to TOC](#toc)

<a name="delete" />

## Delete A Post Or A Comment

[Back to TOC](#toc)