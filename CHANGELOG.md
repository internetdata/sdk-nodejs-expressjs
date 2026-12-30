# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 2.0.19 - 2026-12-30

### Features

- Require @internetdata/internetdata 3.11.0: an async ipSelector is awaited, changing an answer no longer changes the cached one, a base URL with an @ past its host is refused, and allowBots knows three more crawlers ([`418f890`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/418f8900f6347bfd9041f9386e8976bbc6770926))

## 2.0.18 - 2026-12-29

### Fixes

- Require @internetdata/internetdata 3.10.1: an address written with its port is checked, an async skip is awaited, a base URL whose password would send the key elsewhere is refused, and allowBots knows three more crawlers ([`7cc3c45`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/7cc3c4578b9b3da6d1b5ff8f731f6f497f4c2808))

## 2.0.17 - 2026-12-28

### Features

- Require @internetdata/internetdata 3.10.0: a proxy says how it matched, a rejecting onWarn or onError no longer ends the process, and allowBots knows five more crawlers ([`ad78c16`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/ad78c167149a07fbe7a88846d40405c2706a38be))

## 2.0.16 - 2026-12-27

### Fixes

- Require @internetdata/internetdata 3.9.1: cached answers expire on Cloudflare Workers, a throwing onWarn no longer stops the app, and allowBots knows four more crawlers ([`263cec7`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/263cec7b5f7aacabce71ed6c9b3fd999d6ceff67))

## 2.0.15 - 2026-12-26

### Features

- Require @internetdata/internetdata 3.9.0: a wrong base URL is logged, a place carries its region, and allowBots knows eight more crawlers ([`084e64e`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/084e64e9a6cfee567226dfee20f50258b8123c45))

## 2.0.14 - 2026-12-25

### Fixes

- Require @internetdata/internetdata 3.8.1: a condition list entry that names nothing is refused, and allowBots knows seven more crawlers ([`9fbb515`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/9fbb515e0e0c0928835a1d296186b76aa20f9aac))

## 2.0.13 - 2026-12-24

### Features

- Require @internetdata/internetdata 3.8.0: lookups say when a crawler's agent was withheld, and an empty entry in a condition list no longer matches everything ([`de313bf`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/de313bfb7fe7648d289b286cfff2d2f5c6d1c917))

## 2.0.12 - 2026-12-24

### Features

- Require @internetdata/internetdata 3.7.0: a refused key and a failed lookup are logged, and a long User-Agent no longer gets past a block ([`7413c44`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/7413c446abbf84d3cc25571d9409d247001afc45))

### Fixes

- Hand an onBlocked that throws or rejects to your error handler ([`c38f2cb`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/c38f2cb2730789fc6e1b9fd8b29789667defe277))
- Refuse a request whose onBlocked rejects with no error, or with 'route' or 'router' ([`22b3c84`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/22b3c8401fdbb72b5305cd64ed1e52a1f8a4a247))

## 2.0.11 - 2026-12-23

### Fixes

- Require @internetdata/internetdata 3.6.3: its calls are sent under Deno too ([`e1c3393`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/e1c33933b6db1a948cca70102b16fbd6dfcaf972))

## 2.0.10 - 2026-12-23

### Fixes

- Require @internetdata/internetdata 3.6.2: the middleware warns once of a non-public client address, whatever the address ([`48438dc`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/48438dc3df582e3527baaaec604b42bea0f77544))
- README: an address with no key has a quota of its own too ([`59ed96b`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/59ed96bf5b2a8dfac085aea6106107186ccaf5fe))

## 2.0.9 - 2026-12-21

### Fixes

- Require @internetdata/internetdata 3.6.1: a NaN bound is refused when it is built ([`67f967c`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/67f967c82c70d1e842a67c37c3172df43434f713))
- Test corpus: six more crawler terms ([`6981cab`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/6981cab1b514871ea861fe7b03f9762cc7af3887))
- Test corpus: six more crawler terms ([`a6d8d9a`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/a6d8d9a26193bce1fbe6ed5c01501003fb2d061c))
- Test corpus: seven more crawler terms ([`4f274d7`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/4f274d792452d1937adf4049ce40d77ae1436bd5))
- Test corpus: two more crawler terms, and seven agents that are no crawler ([`2ee9ace`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/2ee9ace700eaeb7baf080dc41e962373655f2cbb))
- Test corpus: a bogon's is_place and place, and four more crawler terms ([`04b8615`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/04b8615b9eb7152e5b1993ce245235b19a90c857))

## 2.0.8 - 2026-12-16

### Features

- Require @internetdata/internetdata 3.6.0: block on isPlace and place ([`fed2582`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/fed258213a84abebc39c383c10df484b981963b3))

## 2.0.7 - 2026-12-15

### Fixes

- Require @internetdata/internetdata 3.5.1: an empty error message falls back to the API's rc ([`d426d32`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/d426d325bbf73e420057b689ff5b9045dc49e918))
- README: a paid plan, at the volume you need, with no plan named ([`674a35b`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/674a35b20dd5720ddb209fcaeacb1706e83f83bc))
- Test corpus: two more crawler terms ([`9f7bac6`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/9f7bac60a378907081fb78bc5ebb0d75bb2e6f25))
- Test corpus: five more crawler terms ([`bb2d83f`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/bb2d83fc28f763dac2b647f57bffe740bf009c02))
- README: a header selector believes that header on every connection ([`cdf9832`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/cdf9832908b16edb09210086e582e343f35ce235))
- Test corpus: seven more crawler terms ([`d79aa5e`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/d79aa5e29b15943ffbe55dcd41adb70475210598))

## 2.0.6 - 2026-12-11

### Features

- Warn at build of an option it does not read, on @internetdata/internetdata 3.5.0 ([`0ee6947`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/0ee6947c92577f05045db7965d0af0041189871b))

## 2.0.5 - 2026-12-08

### Fixes

- Require @internetdata/internetdata 3.4.1: allowBots sends the User-Agent of 36 more named crawlers ([`9314545`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/931454551149212c5a27db6f3dc15a65e7c59276))

## 2.0.4 - 2026-12-07

### Features

- Require @internetdata/internetdata 3.4.0: a spent quota's 429 is logged once a minute ([`5382f6c`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/5382f6cb21e061a31df9d365fd25df353eb861ab))

## 2.0.3 - 2026-12-05

### Features

- Require @internetdata/internetdata 3.3.0: isIspproxy and ispproxy ([`1f1ebf2`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/1f1ebf20f165dee75c4deb810dc38b1a26169a31))

### Fixes

- Docs: a free key answers the basics on its quota ([`a24a6a0`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/a24a6a0ca78f84695951dc3de3c1db7f5ce4b702))

## 2.0.2 - 2026-12-03

### Features

- Require @internetdata/internetdata 3.2.0: reverse_ip, reverse_asn, reverse_ns, reverse_mx and a domain's company ([`d4c69dd`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/d4c69dd372012a489f286fe650b8fe60e0380ef5))

## 2.0.1 - 2026-11-29

### Fixes

- Require @internetdata/internetdata 3.1.0: a capped lookup's error is a CappedAnswerError ([`5b76925`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/5b76925ef5bbc013e7be40b2f34f3f59d0fb2568))

## 2.0.0 - 2026-11-29

### Breaking changes

- Require @internetdata/internetdata 3.0.0: a capped lookup fails open and is logged, absent members read absent ([`51ea8f2`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/51ea8f2c3cf5daa5b72fea357e49dfc89639dffc))

## 1.1.3 - 2026-11-29

### Features

- Require @internetdata/internetdata 2.21.0: a lookup answer without company or abuse is read, each reading empty ([`f1898e5`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/f1898e5c41c9b256f6420a846613ca6a6a8ed5eb))

## 1.1.2 - 2026-11-28

### Features

- Require @internetdata/internetdata 2.20.0: allowBots sends only a crawler's User-Agent, at most four an address ([`661dc9c`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/661dc9cb48067466107f0c19d6dbaf7149781ae6))

## 1.1.1 - 2026-11-26

### Features

- Require @internetdata/internetdata 2.19.0: a keyless answer without the bot, carrier, satellite and service flags ([`a877a1c`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/a877a1c9b5a8d5cb2e88e480be5a268c046a81de))

## 1.1.0 - 2026-11-25

### Features

- Let a verified crawler through with allowBots ([`e102ae0`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/e102ae0bfadbdf29a2d4fcc64948c89b212b7702))
- Require @internetdata/internetdata 2.18.0: a user agent sent with a lookup, and allowBots in the middleware core ([`a239340`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/a2393406086102be5ccbb239d3bf3907af5fa267))

## 1.0.11 - 2026-11-24

### Features

- Require @internetdata/internetdata 2.17.0: a condition on a list member matches any element ([`0165860`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/0165860340159001163e2d2e1d68da191f9d4df8))

## 1.0.10 - 2026-11-23

### Fixes

- Require internetdata 2.16.1 ([`876b136`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/876b1366e11b0f0a7e519f652ea3f0e0c232aa2f))

## 1.0.9 - 2026-11-22

### Features

- Require internetdata 2.16.0: block on isBot, and read a paid answer's bot ([`c6cbf3e`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/c6cbf3e10c7a044e188a4acee9edc1042ad8064f))
- README: block crawlers, monitors and scanners with isBot, on every plan ([`0b0ada1`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/0b0ada1abaeadf225074c3448ba48c12a7a3a1d1))

## 1.0.8 - 2026-11-20

### Fixes

- Require internetdata 2.15.0: a paid domain answer's hosting, home page and linking domains ([`dff0d42`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/dff0d426e21aca80d3f59a7b3e462327c88e7f8a))

## 1.0.7 - 2026-11-20

### Fixes

- Require internetdata 2.14.2: the spec re-pinned to 2026.11.20 ([`d5eb3d2`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/d5eb3d29d2711b91570b422e0427176755322f11))

## 1.0.6 - 2026-11-19

### Fixes

- Require internetdata 2.14.1: a reduced answer is cached a minute at most ([`819cda7`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/819cda75b61225df4ac1208677d2dfe23e0a97ab))

## 1.0.5 - 2026-11-18

### Fixes

- Require internetdata 2.14.0: every request names the SDK ([`d4f6f66`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/d4f6f66c4cb14747f052c14edcc6d1d3415e831a))

## 1.0.4 - 2026-11-17

### Features

- Require internetdata 2.13.0: cap_reached on a paid answer past its overage cap ([`1d76c63`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/1d76c6366669c20b89c6af6f9c8c46909c3db19c))

## 1.0.3 - 2026-11-16

### Features

- Require internetdata 2.12.0: an AS's rank, neighbors and hosted domains ([`a14a4c4`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/a14a4c42ce364002ffdf54cab810dc75f442b45f))

## 1.0.2 - 2026-11-15

### Features

- Require internetdata 2.11.0: hosted_domains lists its 10 most popular domains ([`c958c29`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/c958c29ea495dcfc2c9d743f462f56c5ed84524a))

## 1.0.1 - 2026-11-14

### Fixes

- Require @internetdata/internetdata 2.10.1: a 403 can mean the key lacks the ip.lookup scope ([`b224314`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/b224314fa96b59e058ef6dd7714f1a19a9c33ae5))

## 1.0.0 - 2026-11-14

### Features

- Attach the visitor's InternetData record to every request as `req.internetdata`: the location, the network and the company behind the address, and the anonymity and hosting flags your plan serves ([`4b1b46d`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/4b1b46d32e789d5078486c4478584b27ae25d52d))
- Refuse a request with a `blockCondition` written in the shape of a result, by country, network type, anonymity or any other member, with 403 or an `onBlocked` of your own ([`4b1b46d`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/4b1b46d32e789d5078486c4478584b27ae25d52d))
- Choose where the client address comes from: `req.ip` by default, `xffIpSelector`, `headerIpSelector` for a header your edge writes, or a function of your own ([`4b1b46d`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/4b1b46d32e789d5078486c4478584b27ae25d52d))
- Fail open on any lookup failure unless `failClosed` is set, with a 2500 ms bound, no retry and a cache per middleware by default ([`4b1b46d`](https://github.com/internetdata/sdk-nodejs-expressjs/commit/4b1b46d32e789d5078486c4478584b27ae25d52d))
