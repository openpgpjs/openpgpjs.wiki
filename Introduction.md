# Introduction

## Table of Contents

 * <a href="#overview">Visual Overview</a>
 * <a href="#functionalities">Functionalities</a>
 * <a href="#impl-js">Other JavaScript OpenPGP Implementation</a>
 * <a href="#impl-other">Other OpenSource OpenPGP Implementation</a>
 * <a href="#related-projects">Other Related Projects</a>

##<a name="overview" /> Visual Overview

![Visual Overview](https://github.com/openpgpjs/openpgpjs.github.com/raw/master/images/overview.png)

##<a name="functionalities" /> Functionalities

### Key Generation
Things will start to get sticky when we start doing things like key generation...at least from a security standpoint. There are a /lot/ of things that can break a good cryptosystem like PGP due to some oddities of Javascript. We need to be extremely careful when we write this code to make sure it's properly collecting entropy, as well as a few other things. 

### Secure key storage
Another potentially hard thing to keep secure. We should probably have a disclaimer about the fact that this is more or less a feature that's going to be nearly impossible to implement securely without hosing the JS on an SSL secured server. Would take a semi-skilled attacker to really get through either of these, but it wouldn't be unheard of.

### Signature verification
This is already mostly done by myself (fitblip), I've figured out a good way of parsing out keys and text, as well as lots of error checking and whatnot. I also have all the algorithms to verify signatures for V4 keys finished, but can eventually expand them to V3 if we decide it's needed. 

As of right now, I only have SHA256 working properly, but that's just a matter of replacing my hash call with the proper one in the preferred hashing algo/enclosed hashing algo. 

### Encryption/Decryption
Since RSA is essentially already doing the encryption/decryption, this shouldn't be hard. I have all the functions to parse out all the needed values from the public/private keys as well as any signatures we have. Then it's just a matter of getting all the math portions worked out (I recommend prototyping in a more sane language like python so we know the math is correct before just diving into javascript).

### Optimization
My code works for verification, but there are a number of places which I'd like to clean it up and make it run faster & smoother.

##<a name="impl-js" />Other JavaScript OpenPGP Implementation

* Hanewinkel
  * Goal: First known OpenPGP JavaScript implementation
  * URL: http://www.hanewin.net/encrypt/
* Ryan
  * Goal: Zimbra plugin
  * URL: http://fitblip.github.com/JSPGP-Stuffs/pubkey.html
* Mete0r
  * Goal: Core library
  * URL: https://github.com/mete0r/openpgp-js
* Prometheus
  * Goal: Google Mail integration
  * URL: https://github.com/seancolyer/gmail-crypt
  * Contact: sean@colyer.name
* gpg4browsers
  * Goal: Chrome Browser Extension
  * URL: http://gpg4browsers.recurity.com/
* Qooxdoo
  * Goal: Integration into universal javascript framework
  * URL: http://qooxdoo.org/contrib/project/crypto
* GPGTools
  * Goal: Core Library + Mobile Phone GUI
  * URL: https://github.com/GPGTools/Mobile/wiki/Introduction

##<a name="impl-other" />Other OpenSource OpenPGP Implementation

* [GnuPG](http://www.gnupg.org/) (C, most complete OpenPGP implementation)
* [Crypt-OpenPGP](http://search.cpan.org/dist/Crypt-OpenPGP/) (Perl, most complete OpenPGP implementation besides GPG)
* [openpgp-php](https://github.com/singpolyma/openpgp-php)
* [openpgp-python](https://github.com/singpolyma/openpgp-python)
* [openpgp-ruby](https://github.com/singpolyma/openpgp)
* [openpgp-haskell](https://github.com/singpolyma/openphp-haskell)
* [php-gpg](https://github.com/jasonhinkle/php-gpg) (Pure PHP implementation of PGP encryption)

##<a name="related-projects" />Other Related Projects
* [cr-gpg](https://github.com/RC1140/cr-gpg/): A chrome plugin that enables gpg encryption and decryption for the gmail web interface
* [firebreath](http://code.google.com/p/firebreath/): FireBreath aims to be a cross-platform plugin architecture, targeting browsers that support NPAPI and Internet Explorer on Windows, Mac and Linux.
* [domcrypt](https://github.com/daviddahl/domcrypt): fast, native Public Key Encryption exposed to JavaScript/DOMWindows for Firefox
* [FirePG](http://getfiregpg.org/s/home): FireGPG is a Firefox extension that provides an integrated interface to apply GnuPG operations to the text of any web page, including encryption, decryption, signing, and signature verification.
* [CryptoStick](http://www.privacyfoundation.de/crypto_stick/): A secure USB private key storage.

## [[Back to the Main-Wiki|https://github.com/openpgpjs/openpgpjs/wiki]]