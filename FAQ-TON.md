## Contents
  - [Common](#common)
    - [What about exchanges? I want to buy some Grams now.](#what-about-exchanges-i-want-to-buy-some-grams-now)
    - [Will current test Grams be real in the future? Can I use them?](#will-current-test-grams-be-real-in-the-future-can-i-use-them)

  - [Testing and Development](#testing-and-development)
    - [Is https://test.ton.org/download an official resource?](#is-httpstesttonorgdownload-an-official-resource)
    - [Why source code is in two places: https://test.ton.org/downloads and on GitHub?](#why-source-code-is-in-two-places-httpstesttonorgdownloads-and-on-github)
    - [How can I create an account and get free Grams?](how-can-i-create-an-account-and-get-free-grams)
    - [How much can I get from free Gram services?](#how-much-can-i-get-from-free-gram-services)
    - [Where can I found documentation of all the API supported by full nodes?](where-can-i-found-documentation-of-all-the-api-supported-by-full-nodes)

- [Errors and problems](#errors-and-problems)
    - [Error "dyld: Library not loaded: /usr/local/lib/libgflags.2.dylib"](#error-dyld-library-not-loaded-usrlocalliblibgflags2dylib)
    - [I have only "Start" and "Close" messages when I run a node](#i-have-only-start-and-close-messages-when-i-run-a-node)

***

### Common
#### What about exchanges? I want to buy some Grams now.
> At the moment there is only (unofficial) test network, the currency in which costs nothing. Buy Grams is impossible before the launch of the official mainnet - beware scam!

#### Will current test Grams be real in the future? Can I use them?
> Test tokens for tests only, they have no real value and will be useless when mainnet will be launched.

### Testing and Development
#### Is https://test.ton.org/download an official resource?
> There is no official statement that ton.org is related to TON network. But we trust it because:

> 1. This is only one real source of information and code at this moment, and there was no denial from official representatives.
> 2. The updates on https://test.ton.org/download.html show the development of the code, so it does not look like a scam.

#### Why source code is in two places: https://test.ton.org/downloads and on GitHub?
> On GitHub, you can find a bunch of additions like building instructions/docker/ etc. in the pinned README, that devs build around the original source code.

#### How can I create an account and get free Grams?
> You can create an account and get Grams:
> 1. manually according to the instructions ([official README](https://github.com/copperbits/TON/blob/master/docs/HOWTO.md) or [tutorial for Mac by copperbits](https://github.com/copperbits/TON/blob/master/docs/Mac_tutorial.md)). 
> 2. via Telegram bot [@gram50bot](https://t.me/gram50bot) by Johnny Doe
> 3. get Grams in [TON faucet](https://faucet.copperbits.io/)

#### How much can I get from free Gram services?
> You can get as many as wishes.

#### Where can I found documentation of all the API supported by full nodes?
> You can find it in [TON Whitepaper](https://test.ton.org/ton.pdf).

## Errors and problems
#### Error "dyld: Library not loaded: /usr/local/lib/libgflags.2.dylib"
> just do
>
> `brew reinstall glog`
>
> https://github.com/copperbits/TON/issues/7

#### I have only "Start" and "Close" messages when I run a node.
> Your client is outdated. You have to compile it from [source](https://test.ton.org/download.html) manually or download the latest version from [this repo](https://github.com/poma/ton-lite-client/releases/latest).