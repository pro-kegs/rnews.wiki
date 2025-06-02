In this case, we're adding a new newsgroup on a new server.  Using an existing would be easier.

unix setup:

* tedu/config

```
NNTP_SERVER=flak.tedunangst.com
NNTP_USER=
NNTP_PASS=
SUCK_FLAGS=-Z
```

(-Z disables the XHDR NNTP command, which this particular server does not support.  In general it's not needed, though others might be.)

* tedu/sucknewsrc

```
alt.flak -1

```

Quoting from the suck manpage:
```
SUCKNEWSRC
       Suck looks for a file sucknewsrc to see what articles you want and which you already received. The format of sucknewsrc is very simple. It consists of one line for  each  newsgroup.   The  line
       contains two or three fields.

       The first field is the name of the group.

       The second field is the highest article number that was in the group when that group was last downloaded.

       The  third  field,  which is optional, limits the number of articles which can be downloaded at any given time.  If there are more articles than this number, only the newest are downloaded.  If
       the third field is 0, then no new messages are downloaded.  If the command line option -lr is specified, instead of downloading the newest articles, suck will download the oldest  articles  in‐
       stead.

       The fields are separated by a space.

              comp.os.linux.announce 1 [ 100 ]

       When suck is finished, it creates the file suck.newrc which contains the new sucknewsrc with the updated article numbers.

       To  add  a  new  newsgroup, just stick it in sucknewsrc, with a highest article number of -1 (or any number less than 0).  Suck will then get the newest X number of messages for that newsgroup.
       For example, a -100 would cause suck to download the newest 100 articles for that newsgroup.

       To tell suck to skip a newsgroup, put a # as the first character of a line.
```

proline setup:

1. Use `addconf` to add a conference (In this case we're creating a new conference and a new group within the conference). network address is rnews-tedu@localhost, newsgroup is alt.flak. (this is only used for posting)

2. edit the `$/etc/newsys` file so rnews batches know where to go
```
alt.flak=alt.flak
#L tedu/flak 20
```

