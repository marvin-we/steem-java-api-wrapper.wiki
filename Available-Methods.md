<a name="toc"/>

<b>TOC</b><br>
* Follow API

## Database API

## Plugins
The node needs to enable those plugins

## Market API

## Account by key

## History API

## Block Info 

## Block statistics

## Follow API
The <i>follow_api</i> covers all api calls related to blogs, feeds, and followes.

<a name="toc"/>

<b>TOC</b><br>
* [getFollowers](#getFollowers)
* [getFollowing](#getFollowing)
* [getFollowCount](#getFollowCount)
* [getFeedEntries](#getFeedEntries)
* [getFeed](#getFeed)
* [getBlogEntries](#getBlogEntries)
* [getBlog](#getBlog)
* [getAccountReputations](#getAccountReputations)
* [getRebloggedBy](#getRebloggedBy)
* [getBlogAuthors](#getBlogAuthors)


<a name="getFollowers" />

### getFollowers
Use this method to find out if an account is following another one or get a list of all followers of an account.

[Back to TOC](#toc)

<a name="getFollowing" />

### getFollowing

[Back to TOC](#toc)

<a name="getFollowCount" />

### getFollowCount

[Back to TOC](#toc)

<a name="getFeedEntries" />

### getFeedEntries

[Back to TOC](#toc)

<a name="getFeed" />

### getFeed

[Back to TOC](#toc)

<a name="getBlogEntries" />

### getBlogEntries

[Back to TOC](#toc)

<a name="getBlog" />

### getBlog

[Back to TOC](#toc)

<a name="getAccountReputations" />

### getAccountReputations
This next method can be used to get the reputation for one or more accounts. 

Parameters

[Back to TOC](#toc)

<a name="getRebloggedBy" />

### getRebloggedBy
Use this method to find out, which user have resteemed a specific post.

The method requires the author of the post and its permanent link, so a method call could look like this:

```JAVA
List<AccountName> accountNames = steemApiWrapper.getRebloggedBy(new AccountName("dez1337"),
                "steemj-v0-2-6-has-been-released-update-11");
```

The result of this call is a list of account names which have resteemed the given post.

[Back to TOC](#toc)

<a name="getBlogAuthors" />

### getBlogAuthors
Use this method to find out, how many blog entries of which authors have been published by an account.

The method only requires an account name of the blog owner to analzse, so a method call could look like this.

```JAVA
List<PostsPerAuthorPair> blogAuthors = steemApiWrapper.getBlogAuthors(new AccountName("dez1337"));
```

And would return a list of pairs, while earch pair consists of an author name and the number of blog entries that <i>dez1337</i> has resteemed from this author. 

```
ausbitbank: 1
good-karma: 3
...
```

In this case two pairs have been returned, providing the information that <i>dez1337</i> has currently resteemed one post from <i>ausbitsbank</i> in his blog history, and three posts from <i>good-karma</i>.

[Back to TOC](#toc)