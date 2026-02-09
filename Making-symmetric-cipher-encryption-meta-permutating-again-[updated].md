# Welcome to the PermAgainCrypt wiki!

### Thanks to
Normally, thanks to are always at the end of each paper, but the people or organizations I benefited
from while trying to make AES strong again are more important than a simple proof of concept showing
that it works, except on my raw experimental test form.
1. https://bouncycastle.org/
2. https://schneier.com/
3. https://github.com/dotnet/
4. https://github.com/microsoft
5. [https://git.lysator.liu.se/nettle/nettle ](https://git.lysator.liu.se/nettle/nettle)(real easy to read c/c++ code)

![Symmetric Cipher Pipe](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhDkQ1ehNEcmxHaEqLzTGk52XsVSq7mkX4w2JXA9LvA9t7lnNkvdvTVm3f-DiU8Z12p4qAK_eS-oMXCaZ_CwQOMeaECvlAcjQBhR_PRT-XjfRA720Yi-VNaPDg9QoGu88QbdhU_0bw6ArTwz_LTqn2zHetTStE1JWOi8aa62zTvQk0RFjEcEmKoC9DPw-G_/w640-h374/2025-12-10_SymVipherPipe.png)

## Theory

8-staged symmetric block cipher pipeline
An eight staged symmetric block cipher crypto pipeline to improve advanced encryption standard
based on meta DES, 3DES with P-Box S-Box.
The following image shows you an example of a symmetric cipher 8 staged encryption pipe and the
corresponding decryption inverse pipe.
Before entering the encryption pipe, the file can be zipped to avoid huge amount of symmetric
cipher blocks and after exiting the encryption pipe the file can be ascii encoded with base64 mime,
uuencode, xxencode or hex16, because symmetric chipher binary files might lose their block padding.

Implementation is based on my blog article: [Making symmetric cipher encryption meta permutating](https://area23-at.blogspot.com/2024/04/making-symetric-chiffer-encryption.html)
[again, ](https://area23-at.blogspot.com/2024/04/making-symetric-chiffer-encryption.html) including the follwing symmetric cipher algorithms:
* [Aes, ](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)AesLight, [Rijndael](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)
* [Bruce Schneier’s ](https://www.schneier.com/)BlowFish, 2-Fish, 3-Fish
* [Camellia, ](https://en.wikipedia.org/wiki/Camellia_(cipher))CamelliaLight
* [Cast5](https://en.wikipedia.org/wiki/CAST-128), Cast6
* [National security agency’s](https://nsa.gov/) Des, 3-Des, [SkipJack](https://en.wikipedia.org/wiki/Skipjack_(cipher))
* [Dstu7624](https://en.wikipedia.org/wiki/Kupyna)
* [Ghost](https://en.wikipedia.org/wiki/GOST_(block_cipher)), [Idea](https://en.wikipedia.org/wiki/International_Data_Encryption_Algorithm), [Noekeon](https://en.wikipedia.org/wiki/NOEKEON)
* [RC2](https://de.wikipedia.org/wiki/RC2_(Blockchiffre)), [RC5](https://en.wikipedia.org/wiki/RC5)32, [RC5](https://en.wikipedia.org/wiki/RC5)64, [RC6](https://en.wikipedia.org/wiki/RC6)
* [SEED](https://en.wikipedia.org/wiki/SEED)[SM4](https://en.wikipedia.org/wiki/SM4_(cipher)), 
* [Serpent](https://en.wikipedia.org/wiki/Serpent_(cipher)), Tnepres
* [Tea](https://de.wikipedia.org/wiki/Tiny_Encryption_Algorithm), [XTea](https://en.wikipedia.org/wiki/XTEA)
* and my own simplest symmetric block cipher alogrithms: ZenMatrix, ZenMatrix2

### Most blockcipher algorithms break on a lot of 0 byte inside
Most blockcipher algorithms break, when you fill a > 2x BLOCKSIZE (byte)0 inside a text or some
other file. You can generate such a NULL block with linux dd:
`sudo nice -n -17 dd if=/dev/zero of=/mnt/h/zeros.txt bs=4k count=64`

That’s why we have added a gzip, bzip2, zip before to compress illegal character blocks inside the
file to encrypt.

### Code Examples
CSharp Code Example

`/* CSharp constructing a CipherPipe */
// 1 with parameter key`

`string hash = KeyHash.Hex.Hash(key);`

`CipherPipe cPipe = new CipherPipe(key, hash,`
    `EncodingType.Base64, ZipType.None, KeyHash.Hex,`
    `CipherMode2.ECB);`

`// 2. with an array of ciphers, e.g. BlowFish;TwoFish;ThreeFish`

`string algos = "BlowFish;TwoFish;ThreeFish";`

`CipherEnum[] pipeAlgos = CipherEnumExtensions.ParsePipeText(algos);`

`cPipe = new CipherPipe(pipeAlgos, 8,`
    `EncodingType.Base64, ZipType.None, KeyHash.Hex,
    `CipherMode2.ECB);`

`/* calling CipherPipe encrypt or decrypt */`

`string s = "Text to encrypt", key = "myKey", hashIv = KeyHash.Hex.Hash(key);`

`// encrypt text`

`string encryptext = cPipe.EncrpytTextGoRounds(s, key, hashIv,`
    `EncodingType.Base64, ZipType.None, KeyHash.Hex,`
    `CipherMode2.ECB);`

`// encrypt bytes`

`byte[] fbytes = System.Text.Encoding.Utf8.GetBytes(s);`

`byte[] cbytes = cPipe.EncryptEncodeBytes(fileBytes, key, hashIv,`
    `EncodingType.Base64, ZipType.None, KeyHash.Hex,`
    `CipherMode2.ECB);`

`// decrypt text`

`string dcrypt = cPipe.DecryptTextRoundsGo(encryptext, key, hashIv,`
    `EncodingType.Base64, ZipType.None, KeyHash.Hex,`
    `CipherMode2.ECB);`

`// decypt bytes`

`byte[] outBytes = cPipe.DecodeDecrpytBytes(cbytes, key, hashIv,`
    `EncodingType.Base64, ZipType.None, KeyHash.Hex,`
    `CipherMode2.ECB);`

## Software
Source code of PermAgainCrypt is hoted at Github. [Github releases](https://github.com/heinrichelsigan/PermAgainCrypt/releases) contain compiled and linked .exe files for windows, but most users prefer download from a seperate download site [https://cqrxs.eu/](https://cqrxs.eu/).

### Git: PermAgainCrypt minimalistic repository
[github.com/heinrichelsigan/PermAgainCrypt](https://github.com/heinrichelsigan/PermAgainCrypt/)

### Download
Go to [https://cqrxs.eu/](https://cqrxs.eu/) or [https://io.cqrxs.eu/](https://io.cqrxs.eu/) and choose latest version. You can directly go to
the download area [https://cqrxs.eu/download/](https://cqrxs.eu/download/) or [https://io.cqrxs.eu/download/](https://io.cqrxs.eu/download/)


