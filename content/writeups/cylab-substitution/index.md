---
title: "CyLab: Substitution 0-2"
date: 2026-12-14T15:48:36+01:00
draft: false
summary: "Cracking simple substitution ciphers."
categories: ["CyLab Security Academy"]
tags: ["Encryption", "Substitution Cipher", "Cryptography", "Medium", "Monoalphabetic"]
---

## Overview

- **Platform:** CyLab Security Academy
- **Category:** Cryptography
- **Difficulty:** Medium

## substitution0

We are given the following ciphertext:
```text
DJHMILABFORYVGNKUXQSCPEWZT 

Bixickng Yiaxdgm dxnqi, efsb d axdpi dgm qsdsiyz dfx, dgm jxncabs vi sbi jiisyi
lxnv d aydqq hdqi fg ebfhb fs edq ighynqim. Fs edq d jidcsflcy qhdxdjdicq, dgm, ds
sbds sfvi, cgrgneg sn gdscxdyfqsq—nl hncxqi d axids kxfti fg d qhfigsflfh knfgs
nl pfie. Sbixi eixi sen xncgm jydhr qknsq gidx ngi iwsxivfsz nl sbi jdhr, dgm d
ynga ngi gidx sbi nsbix. Sbi qhdyiq eixi iwhiimfgayz bdxm dgm aynqqz, efsb dyy sbi
dkkidxdghi nl jcxgfqbim anym. Sbi eifabs nl sbi fgqihs edq pixz xivdxrdjyi, dgm,
sdrfga dyy sbfgaq fgsn hngqfmixdsfng, F hncym bdxmyz jydvi Ockfsix lnx bfq nkfgfng
xiqkihsfga fs.

Sbi lyda fq: dhdmivz{5CJ5717C710G_3P0YC710G_6D8H4822}  
```

My first instinct was to try simple rotation ciphers (like ROT13), but none of them produced readable output. Anyway, we know that `dhdmivz` must decrypt to `academy`. That alone reveals six key mappings:

| Plaintext | Ciphertext |
|------------|-----------|
| a          |   d       |
|       c    |   h       |
| d          |   m       |
| e | i| 
|m|v|
|y|z|

Using [dCode's substitution solver](https://www.dcode.fr/substitution-cipher), I entered these mappings and got a partially decrypted text. The very first line of the ciphertext is: `AJCDELABFORYMGNKUXQSCPEWYT`. This is exactly 26 characters - aka. the alphabet. The a, c, d, e, m and y are all in the correct places. 

To finish this task, just map according to the alphabet. 


## substitution1
We are given the following ciphertext:
```text
TAHd (dqela hel tkfaclx aqx hzko) klx k abfx eh tevfcaxl dxtcliab tevfxaiaier. Teraxdakrad 
klx flxdxraxu yiaq k dxa eh tqkzzxroxd yqitq axda aqxil tlxkaijiab, axtqritkz (kru 
oeeoziro) dnizzd, kru fleszxv-dezjiro ksiziab. Tqkzzxroxd cdckzzb tejxl k rcvsxl eh 
tkaxoelixd, kru yqxr dezjxu, xktq bixzud k daliro (tkzzxu k hzko) yqitq id dcsviaaxu ae kr 
erzirx dteliro dxljitx. TAHd klx k olxka ykb ae zxklr k yiux kllkb eh tevfcaxl dxtcliab 
dnizzd ir k dkhx, zxokz xrjilervxra, kru klx qedaxu kru fzkbxu sb vkrb dxtcliab olecfd 
klecru aqx yelzu hel hcr kru flktaitx. Hel aqid fleszxv, aqx hzko id: ktkuxvb
{HL3MC3RTB_4774TN5_4L3_T001_7S0043K0}   
```

Same starting point as before: the tail `ktkuxvb{` must be `academy{`. This results in the following mappings:

| Plaintext | Ciphertext |
|--------|-----------|
|a|k|
|c|t|
|d|u|
|e|x|
|m|v|
|y|b|

In the first task, the phrase `the flag is` appears right before the flag. The corresponding ciphertext fragment (`aqx hzko id`) therefore results in six more mappings:
| Plaintext | Ciphertext |
|--------|-----------|
|t|a|
|h|q|
|f|h|
|l|z|
|g|o|
|s|d|

From here, the remainder was identified through pattern recognition. `CAFTCLE THE FLAG` is `CAPTURE THE FLAG` (p --> f, u --> c, r --> l). Furthermore, `PLAYED SY MARY SECURITY GREUPS
AREURD THE YERLD FER FUR ARD PRACTICE` resulted in b --> s, n --> r, o --> e, and w --> y.

Lastly, `CREATIJITY` maps v --> j; `SNILLS` maps k --> n; and `FR3MU3NCY` maps q --> m. This is enough mappings to get the flag.


## substitution2
We are given the following ciphertext:
```text
maucuusndmduyucwvkmaucpuvvudmwfvndauianxadbakkvbkhgzmucdubzcnmqbkhgumnmnkednebvzinexbqfucgwmcnkmweizdbqfucbawvvuexumaudubkhgumnmnkedokbzdgcnhwcnvqkedqdmuhdwihnendmcwmnkeozeiwhuemwvdpanbawcuyucqzduozvweihwclumwfvudlnvvdakpuyucpufuvnuyumaugckgucgzcgkdukowanxadbakkvbkhgzmucdubzcnmqbkhgumnmnkendekmkevqmkmuwbaywvzwfvudlnvvdfzmwvdkmkxumdmziuemdnemucudmuineweiusbnmuiwfkzmbkhgzmucdbnuebuiuouednyubkhgumnmnkedwcukomuevwfkcnkzdwoowncdweibkhuikpemkczeenexbaublvndmdweiusubzmnexbkeonxdbcngmdkoouedukemaukmaucaweindauwynvqokbzduikeusgvkcwmnkeweinhgckyndwmnkeweikomueawduvuhuemdkogvwqpufuvnuyuwbkhgumnmnkemkzbanexkemaukoouednyuuvuhuemdkobkhgzmucdubzcnmqndmaucuokcuwfummucyuanbvuokcmubauywexuvndhmkdmziuemdnewhucnbweanxadbakkvdozcmaucpufuvnuyumawmwezeiucdmweinexkokoouednyumubaenrzudndudduemnwvokchkzemnexweuooubmnyuiuoueduweimawmmaumkkvdweibkeonxzcwmnkeokbzduebkzemucuineiuouednyubkhgumnmnkedikudekmvuwidmziuemdmklekpmauncueuhqwduooubmnyuvqwdmuwbanexmauhmkwbmnyuvqmanelvnluwewmmwblucwbwiuhqndwekoouednyuvqkcnuemuianxadbakkvbkhgzmucdubzcnmqbkhgumnmnkemawmduuldmkxueucwmunemucudmnebkhgzmucdbnuebuwhkexanxadbakkvucdmuwbanexmauhuekzxawfkzmbkhgzmucdubzcnmqmkgnrzumauncbzcnkdnmqhkmnywmnexmauhmkusgvkcukemaunckpeweiuewfvnexmauhmkfummuciuoueimaunchwbaneudmauovwxndwbwiuhq{E6C4H_4E41Q515_15_73I10Z5_9O106F2U}
```

No spaces and no capitalization here, just characters. We know that the last seven characters before the `{` is `academy`, so `wbwiuhq` = `academy`. This results in the following mappings:

| Plaintext | Ciphertext |
|--------|-----------|
|a|w|
|c|b|
|d|i|
|e|u|
|m|h|
|y|q|

Next, I used [dCode's trigram analysis](https://www.dcode.fr/trigrams). The most frequent trigram in the ciphertext is `MAU`. Since `the` is by far the most commom trigram in English, I mapped t --> m and h --> a.

The partially decrypted tail now read `theovaxndacademy`. This is `the flag is` pattern, which gave the mappings f --> o, l --> v, g --> x, i --> n, s --> d. 

At this point, many words were obvious. By simple deduction I mapped the following letters: r --> c, x --> s, v --> y, b --> f, o --> k, w --> p, p --> g, u --> z, n --> e, k --> l, and q --> r.