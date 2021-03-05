# mkcod

## stack

1. python3
2. https://github.com/tweepy/tweepy
3. sqlite3 i think?

## api

https://docs.tweepy.org/en/latest/api.html#API.update_status

cmd   | params   | desc
------|---------|---
twit  | `<string>` | sends a tweet
quote | `<nick>`   | tweets the last msg <nick> has said in channel
reply  | `<string>` | sends a tweet as a thread reply to the last tweet pasted in channel

## streaming or polling

We need to decide if we stream or search/query over some interval:

* https://docs.tweepy.org/en/latest/streaming_how_to.html
* https://developer.twitter.com/en/docs/twitter-api/rate-limits#v2-limits


## brainstorm

* where will this be hosted? can many people Own that?
* what about a mqtt/irc bridge that fucks w/ mqtt client apps?
  - https://github.com/eclipse/paho.mqtt.python


## resources

* https://developer.twitter.com/ja/docs/basics/response-codes

