# WP
## TEA
找到程序的主函数，发现是将v5作为密钥，将用户输入的内容的偶数位跟v5一起传入sub_14001109B函数进行加密，然后将加密完的内容存入v8的偶数位，将用户输入内容的奇数位存入v8的奇数位。最终将v8与v6进行比较

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795331729105-612eb2d2-68f9-4606-b5a9-ce9a8f886101.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795332148161-1112f612-0d9a-4866-ac2d-6a47317b2355.png)

发现函数sub_14001109B的加密过程就是TEA算法加密，但注意只加密偶数位，因此在解密的时候只解密偶数位

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795332004104-be4395ab-8300-4bc7-b7b6-40672d759b6c.png)

进行解密代码的撰写

```plain
#include<stdio.h> 
#include<stdlib.h> 
#include<stdint.h> 
#include<string.h> 
#define DELTA 0x114514

void tea(uint32_t* flag, uint32_t* Key)
 {
  uint32_t sum = DELTA * 32; 
  int i;
  uint32_t v1 = flag[0]; 
  uint32_t v2 = flag[1]; 
  for (i = 0; i < 32; i++)
   { v2 -= ((v1 >> 5) + Key[3])^ (v1 + sum) ^ ((v1 << 4) + Key[2]); 
     v1 -= ((v2 >> 5) + Key[1])^ (v2 + sum) ^ ((v2 << 4) + Key[0]); 
	 sum -= DELTA;
    }
    flag[0] = v1; 
    flag[1] = v2; 
}

int main() 
{
  uint32_t Key[4] = { 0x11451419, 0x19810114, 0x51419198, 0x10114514 };
  uint32_t enc[11] = { 0x78C594AB,0x22813B59,0x472A3144,0xF255108A,0x045CFB34,0x3949EA0C,
                       0xCB760968,0x1559C979,0xDEF9929D,0x071D1AAB,0x00000000 };
  int i;
  for (i = 0; i < 5; i++)
   { tea(&enc[i * 2], Key); }
    printf("%s", enc);
	 return 0;
 }
```

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795332244284-1f0f757c-4e10-45bd-9a2d-868122953d39.png)

## pyc
下载完发现是一个pyc文件，它是python的字节码文件，需要反编译为.py源码。找一个反编译网站进行反编译得出.py源码，发现是进行了凯撒加密

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795333821749-6c0b8516-7518-4592-89a5-3e918e34a736.png)

根据原代码的逻辑，编写解密代码并运行

```plain
def caesar_cipher_decrypt(text, shift):
    result = []
    for char in text:
        if char.isalpha():
            if char.islower():
                # 解密：原本加 shift，现在减 shift
                new_char = chr(((ord(char) - ord('a')) - shift) % 26 + ord('a'))
            elif char.isupper():
                new_char = chr(((ord(char) - ord('A')) - shift) % 26 + ord('A'))
            result.append(new_char)
            continue
        # 非字母（如括号、下划线、数字等）原样保留
        result.append(char)
    return ''.join(result)
cipher_text = 'wyomdp{I0e_Ux0G_zim}'
shift = 114514
flag = caesar_cipher_decrypt(cipher_text, shift)
print("解密结果:", flag)
```

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795334110939-1164c9dd-23eb-42b7-9d2b-7c00c9a5e54f.png)

## have_fun
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795861035355-bf837529-7ca3-4975-b976-020f64c84f6b.png)

sub_140001210窗口过程（WndProc），所有窗口消息（点击、绘图、按键、弹窗）都在这里处理，进入这个函数

 <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795861187814-13b85473-c329-403a-91dd-f2d63ba5bf17.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795861543724-a3aef947-ad70-4e81-a2b2-245e391d7fe7.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795861295908-b9040767-617a-4195-b8d0-6f2f3129553a.png)

注意到这个地方运用switch列出三种不同的情况，并且我在运行该程序的是时候，刚还对应三种的项目选择，然后猜测0x9c42u对应交互部分即参与flag输入和flag的检测。进入0x9c42u之下的DialogFunc函数，发现了很重要的逻辑将输入的字符串进行异或0x2A，并与aGeoiLqbj里面的内容相比对，如果比对不成功，就结束

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795861419215-2b530e36-7e38-4b32-8898-8979af3a2d1f.png)

因此需要查看aGeoiLqbj里面具体的内容，将里面的内容异或0x2A之后就能得到flag

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795861769802-78e2143a-984d-4985-a1f3-d46a73320b96.png)

但在DialogFunc函数里说明输入长度必须是 16 个字符（这里忘记截图了，组长你知道就行），然后text的部分我看不懂，下面给的数据明显不够16个字符，然后询问了AI相关的内容

text "UTF-16LE", 'GEOI^LQbj\' 这一行并不是注释，它实际上定义了 GEOI^LQbj\ 这一串字符！因为 IDA 识别到了 db 1Eh前面的字节，把它当成了 UTF-16 字符串。
  如果 'GEOI^LQbj\' 是宽字符，那么它在内存里是：
 47 00 45 00 4F 00 49 00 5E 00 4C 00 51 00 62 00 6A 00 5C 00（共 20 字节）
 紧接着就是 1E 00 75 00 4C 00 7F 00 44 00 57 00 00 00。
 所以，完整的宽字符目标序列是：
0x0047, 0x0045, 0x004F, 0x0049, 0x005E, 0x004C, 0x0051, 0x0062, 0x006A, 0x005C, 0x001E, 0x0075, 0x004C, 0x007F, 0x0044, 0x0057
 将这些字符串与0x2A进行异或之后就是正确的flag:moectf{H@v4_fUn}

## upx_revenge
这道题，出题人已经说了不能用UPX -d直接进行脱壳，然后我之前不是很了解其他脱壳的方法，就查询了一下，比较简单的一般是修改了UPX的标志位

我用010Editor打开没有脱壳的程序，与之前能正常脱壳的程序进行比较，发现是UPX！标志位被删除了

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795862845683-e802923d-5d7a-479c-9b9c-f70382b292ea.png)

这是正常能进行自动脱壳下有UPX！的标志位55 50 58 21，这题是我前两天做的，增添标志位的图片我忘记截图了但成功脱壳了 

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/webp/67835331/1795863020037-0fc3982c-0ab1-4d8f-89be-3a9f052ebcd9.webp)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795864266621-b3a4fcca-dcd6-4ebd-a65d-acee0c1a3f3a.png)

然后正常将托脱壳之后的程序拖入ida，主函数里面看到类似密文的东西，将密文与V4比较之后，如果相同就正确

我正常查看字符串窗口

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795864288455-dcd916a4-34c7-456d-8066-ff4f2f0e3312.png)

这里给了提示是base64表，然后再c语言里\\相当于\,我一开始以为是正常的base64表就正常用相应的转换网站进行查找，可惜是乱码，应该是改了base64表

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795864484802-de64adc2-8ef1-42ca-a12d-c6f9d29dea4b.png)

只能继续回到主函数查看逻辑，想到看看V4的内容，发现V4是由Buf1赋值的，往前查看Buf1

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795864660536-0d8e81c3-6e72-48a5-83ba-1b00dd27fd82.png)

sub_140001300(Buf1);应该就是将Buf1进行加密的函数操作，再查看上一步sub_140001230(&Block);的函数操作，发现是将Block地址里面的内容进行异或操作，接下来就是寻找Block地址里的内容

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795864788444-23ecdb60-56e1-4422-968a-f96b30de3df9.png)

我从头查看函数表里面的函数，果然功夫不负有心人，第一个函数就是给Block地址赋值数据，即将标准的base64表赋值给Block。那大概整个函数逻辑就是将标准地base64表做完异或处理，用魔化后的表加密输入的flag,最后与lY7bW=\\ck?eyjX7]TZ\\}CVbh\\tOyTH6>jH7XmFifG]H7进行相同比较

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795865017108-0df4f48c-e0e0-4444-80e1-866b4b4e7c6e.png)

但我将标准表做了异或之后发现只剩63个字符，纳尼，然后我询问AI才发现是因为q=0x71,0x71^0x0E=0x7F,

而0x7F是DEL控制字符，不会显示也不是空格。换一种思路将密文^0x0E，再和标准的Base64表一起解密

密文异或结果：bW9lY3Rme1kwdV9SZTRsMXlfRzAwZF80dF9VcHghISF9

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795865708914-1f2ed15e-3cbf-41d3-a282-de42f2bc93f2.png)

## guess
我原本想正常查看为代码，但是发现某个地址出现了异常

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795865884054-d7b7c655-76c6-4a82-aedf-448d4f53549b.png)

我将相应地址的那个部分nop掉，发现能正常查看为代码。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795866107529-f0743ae9-b9be-4c70-a9ce-3212fcc6f061.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795866211332-d449d905-05b5-47cc-927f-b352f44ceb70.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795866127591-8c012b05-9175-431a-bad7-5a5469b3c24f.png)

我发现他的这个程序就是让用户从0~99猜一个数，如果猜对了就给 flag。然后在我的坚持不懈下，我猜了一个34。发现是对的，然后于是在那个黑窗口就直接获得了 flag

然后我想着查看一下这个程序到底是如何加密明文 flag我发现在主函数的内容里用了一个 RC4函数，然后我点进去查看函数的逻辑，发现果然是 RC4加密算法，

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795866386321-e966d998-e688-49c0-8aa8-5e2288c44d61.png)



<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795866394612-da344fa7-17cd-40ec-84f2-9ca76cfd6564.png)

标准RC4 算法中 j = (j + S[i] + key[i % key_len]) % 256﻿。但这段代码里加了 + 42。这意味着它是一个魔改版的 RC4。如果不加 42，解出来的数据就是乱码。然后我想着在字符串窗口寻找密文和钥匙

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795866751457-1e984c4d-1330-4983-a8ab-6ce4a958a9ca.png)

下面的大概率是密文，上面的大概率是钥匙，尝试将两个东西传入 RC 解密代码里，发现能正常解出flag

```plain
def decrypt_rc4(hex_cipher, key_str, use_42, use_j_index):
    try:
        cipher_bytes = bytes.fromhex(hex_cipher)
    except ValueError:
        return "十六进制密文格式错误，请检查是否有非 0-9/A-F 的字符"
        
    S = list(range(256))
    j = 0
    key_len = len(key_str)
    
    # KSA 阶段
    for i in range(256):
        # 决定使用 i 还是 j 作为 key 的索引
        index = j if use_j_index else i
        key_byte = ord(key_str[index % key_len])
        
        magic_num = 42 if use_42 else 0
        
        j = (j + S[i] + key_byte + magic_num) % 256
        S[i], S[j] = S[j], S[i]
        
    # PRGA 阶段
    i = 0
    j = 0
    plaintext = bytearray()
    
    for c in cipher_bytes:
        i = (i + 1) % 256
        j = (j + S[i]) % 256
        S[i], S[j] = S[j], S[i]
        t = (S[i] + S[j]) % 256
        plaintext.append(c ^ S[t])
        
    # 尝试使用 utf-8 和 gbk 解码
    for encoding in ['utf-8', 'gbk', 'latin-1']:
        try:
            return plaintext.decode(encoding)
        except UnicodeDecodeError:
            continue
    return plaintext.hex() # 如果都解不出来，返回十六进制

ciphertext = "464DCF81DE6F2E16BE203F10565CCDBFF18CCD6A45967D20DC558FB76C0CC3AE07D154"
key = "moectf2025"

print(f"测试密钥: {key}")
print(f"密文长度: {len(bytes.fromhex(ciphertext))} 字节\n")
print("-" * 50)

combinations = [
    (True, False, " 使用 i 索引, 加 42)"),
]

for use_42, use_j, desc in combinations:
    result = decrypt_rc4(ciphertext, key, use_42, use_j)
    print(f"[{desc}]")
    
    # 判断一下解出来的是不是看起来像正常的 flag 内容
    if all(32 <= ord(c) <= 126 for c in result):
        print(f"结果: moectf{{{result}}}\n")
    else:
        print(f"结果(乱码): {result}\n")
```

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795867090487-e8015fc9-255c-4f74-bcb2-249bf51bb8c9.png)

## A simple program
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795867227109-65c5d510-9f05-4b7e-ab53-96de4df5ac7d.png)

主函数逻辑大概就是将字符串1和字符串2进行比较，字符串1就是用户输入的字符串2。然后现在需要查看字符串2的内容，发现字符串2是指向另一个地方，然后点击aMoectfThisIsAF，我发现竟然就是 flag，然后我就将 flag 填到那个平台的终端，结果平台判定这个 flag是错误的

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795867313490-1ce01fad-0a91-4406-a781-4cccc76911c6.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795867304570-da72d36c-3e48-4572-bf48-d9a4884e83df.png)

我实在不理解为什么？然后我就只能去看那个解题的提示：TlsCallback中修改了strncmp的函数逻辑，变成了一个简单异或

我就疑惑这是什么？之前的学习文档里完全没有说过，于是继续搜索相关内容：
在 TlsCallback（TLS 回调，一般是 Windows 的 TlsCallback/ 线程本地存储回调，常用于反调试、壳、恶意代码）里hook / 替换 strncmp，把它改成异或比较，是很典型的静态混淆 + 动态篡改手段：  
  整体路线：先找到 TlsCallback → 在里面找改 strncmp 的 hook 代码（IAT Hook / Inline Patch）  
 整体路线：先找到 TlsCallback → 在里面找改 strncmp 的 hook 代码（IAT Hook / Inline Patch）  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795867768727-f8a521f2-b612-431e-870a-5a2b9f062e84.png)

Ctrl + E 的默认功能是 跳转到程序入口点，通常是 start 函数或 main 之前初始化代码的位置，我果然看到一个除main函数的另一个函数,进入这个函数

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795868045538-1c412871-472a-4146-89c0-445f88a89c00.png)

AI: 这个 sub_401570 是封装好的 IAT Hook 函数，作用：找到 api-ms-win-crt-string-l1-1-0.dll 的 strncmp，把 IAT 指针替换成 sub_401510。意思是说表面上伪代码显示调用的strncmp函数，实际上发挥作用的是sub_401510,于是进入这个函数里查看逻辑

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795868281127-63482d4c-cdd0-4ea7-a76b-a9e20e0e98d4.png)

感觉这个逻辑很奇怪，像是v3首地址的内容在跟v3其他下标做异或之后的内容·对比，但我还是点击了byte_4031A4 进行查看

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795869044797-fd3d94ef-5154-49da-b51f-79684777b42c.png)

发现将这些数据异或之后就是正确的ctf，感觉这个题有bug

```plain
cipher = [0x4E,0x4C,0x46,0x40,0x57,0x45,0x58,0x7A,0x13,0x56,0x7C,0x73,0x17,0x50,0x50,0x66,0x47,0x02,0x02,0x5E]
key = 0x23
plain = bytes([b ^ key for b in cipher])
print(plain.decode())
```

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795869216591-b6198f51-08b9-4df0-94db-e8eafc730a87.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795869276209-f896da9a-b012-49f3-affc-9c1004dd30c9.png)

## Two cups of tea
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795930228188-f5509d8c-874a-48bb-a08a-56c77471732c.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795930239930-403efbce-72a6-4d40-a0ba-e1fce741afae.png)

根据主函数逻辑大概就是将输入的内容进行加密之后与v15进行比较，原本以为挺简单的TEA算法，结果查看完加密函数的逻辑，发现跟一般的不一样，果然跟题目很相关，两杯茶，对应程序用到了两个TEA类加密算法

密函数的逻辑，发现跟一般的不一样，果然跟·题目很相关，两杯茶，对应程序用到了两个TEA类加密算法
 sub_140001070 其实是一个 XTEA 解密函数。它把 v10（8个字节的数据）当作密文，把 [2, 0, 2, 5]（即 v12, v13, v14 拆开后的值）当作密钥，进行了 32轮 解密。

脚本里的 enc_bytes = bytes([0xAF, 0x1C, 0x94, 0xB8, 0xA7, 0xC6, 0xFC, 0xD0]) 正是把 0xD0FCC6A7B8941CAF 按照小端序拆开的字节。

解密后得到新的 8 个字节。程序把这 8 个字节转成 2 个 32 位整数，再拼上后面的 0x12345678(v13) 和 0x9ABCDEF0 (v14)，组成了一个 128 位的终极密钥k。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795930874745-b1f42386-f766-4e75-938e-c2a592b2ddd8.png)

sub_1400015E0 是一个魔改版的 XXTEA 加密函数（11 轮）。它使用第一步算出来的终极密钥 k，把这 40 个字节进行加密。
 加密后，这 40 个字节变成了 10 个 32 位的整数，保存在 v16 指向的内存里。


程序把加密后的结果，逐个和 v15 比对。如果全等，说明输入的 40 个字符是正确的 Flag。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795930993322-41558cea-9606-45b9-9f63-7d715d3beed7.png)

对于我来说写一个解密脚本太难了，中间涉及了好多字符字节的转换

然后就参考了答案的的解密脚本，发现太奇妙了。虽然我直接使用了这个脚本，但我也进行了详细的分析

```plain
from regadgets import *
enc_bytes = bytes([0xAF, 0x1C, 0x94, 0xB8, 0xA7, 0xC6, 0xFC, 0xD0])
k1 = [2, 0, 2, 5]  
buff = [1566723124, 2250899117, 2635151259, 4241830417, 1175413710, 
        3313593960, 4266852525, 167777774, 2550586299, 4014614088]

decrypted_enc_bytes = xtea_decrypt(enc_bytes, k1, rounds=32)

k = byte2dword(decrypted_enc_bytes[:8]) + [0x12345678, 0x9ABCDEF0]

buff_bytes = dword2byte(buff)
flag_bytes = xxtea_decrypt(buff_bytes, k, shift_func=xxtea_std_shift)

print(f"flag: {flag_bytes.decode('utf-8')}")
```

这里取了解密后字节流的前 8 个字节，转成了 2 个 uint32，然后拼接上 v13 和 v14 的常量。

这对应了 main 函数里：v12 = v10

```plain
k = byte2dword(decrypted_enc_bytes[:8]) + [0x12345678, 0x9ABCDEF0]
```

>shift_func=xxtea_std_shift这说明用的 regadgets库里的 XXTEA 解密，和标准的 XXTEA 移位逻辑是一致的

```plain
flag_bytes = xxtea_decrypt(buff_bytes, k, shift_func=xxtea_std_shift)
```

### 字节转换的注意点
主函数里有 v10 = 0xD0FCC6A7B8941CAF。这是一个 64 位整数。

在 x86/x64 架构下，内存是小端序（Little-Endian）。低位字节存放在低地址。

```plain
enc_bytes = bytes([0xAF, 0x1C, 0x94, 0xB8, 0xA7, 0xC6, 0xFC, 0xD0])
```

XTEA 解密后，会得到 8 个字节的明文（对应原来的V10被改写）。接下来要把这 8 个字节变成 XXTEA 的密钥。

XXTEA 需要的是 32 位整数数组 ﻿k[0], k[1], k[2], k[3]﻿。所以这 8 个字节必须两两一组，按小端序拼成两个 32 位整数。

```plain
k = byte2dword(decrypted_enc_bytes[:8]) + [0x12345678, 0x9ABCDEF0]
```

buff就是反编译代码里的v15[10]数组，这是比对用的密文，本质上是 10 个 32 位整数。
sub_1400015E0这个加密函数，是直接把v16内存里的字节当成整数数组进行加解密。所以在把v15丢进 Python 的xxtea_decrypt之前，必须把这 10 个整数还原成 40 个字节的原始内存状态。

```plain
buff = [1566723124, 2250899117, ...]
buff_bytes = dword2byte(buff)
```

# 额外知识点补充
## UPX
在前面做题的过程中发现UPX加壳和脱壳并不再是简单用UPX工具直接操作，作者对那个UPX进行了魔改

因此需要详细了解一下UPX的加壳和脱壳原理，不同的魔改情况

### 加壳原理
构造新区段：以Windows PE文件为例，UPX通常会添加或利用特定的区段来存放内容。例如，创建一个空的 UPX0 区段，用于在内存中接收解压后的原始代码；同时生成 UPX1 区段，里面存放着压缩后的原始数据以及一小段解压代码（Stub）。此外，可能还有 UPX2 区段用于存放解压时所需的导入表信息。

修改入口点（OEP）：加壳后，程序的执行入口不再指向原始代码，而是指向UPX添加的那段解压代码（Stub）。原始程序的入口点（OEP，Original Entry Point）被隐藏起来。

UPX2通常体积很小，它的作用是辅助UPX1中的Stub在运行时重建原始程序的导入地址表(AT).

当原始程序被压缩后，它的导入表(记录了需要调用哪些系统DLL函数的信息)也被一并压缩了。UPX2中存放了重建这个导入表所需的元数据或结构化信息。Stub在执行时，会利用uPx2中的信息，解析出原

始程序真正依赖的函数，并在内存中重建出正确的IAT，从而让解压后的程序能够正常调用系统APl。

有时，如果原始程序本身没有资源段，UPX可能会用uPx2 来存放一些必要的资源或导入信息，但其核心角色依然是服务于导入表的重建工作。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795843572562-6fc22c2f-fb47-4bac-a065-cd4dc42d6844.png)

UPX2有些被加壳的程序会出现

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795843942178-ec4acef9-cbff-4cbe-bfc2-51b0a0aa4df1.png)

该图从左到右显示的内容分别是

发行版本号

upx文件魔数

压缩版本格式号

文件格式

压缩方法

前面的题目就是删除了upx文件魔数，导致文件不能正常脱壳

### 脱壳原理
去壳的目标是绕过Stub的解压过程，直接获取内存中还原后的原始程序。

但一般作者会设坑不能自动脱壳需要借助x64dbg进行手动脱壳

1.寻找OEP：这是去壳最关键的一步。因为UPX是压缩壳，其Stub执行的最后一步就是跳转到OEP。分析者会利用调试器，在Stub代码中寻找那个最终的跳转指令（如 jmp 或 call），或者利用ESP定律等技巧，定位到跳转的目标地址，即OEP。

2.转储内存：当程序运行到OEP时，意味着原始代码已经被完整地解压并还原到内存中了。此时，使用调试器或专用工具（如LordPE、Scylla）将进程的内存镜像完整地转储（Dump）下来，保存为一个新文件。

3.修复文件：转储出来的文件通常还不能直接运行，因为它的导入表（IAT）可能被Stub修改过，或者区段属性不对。需要用工具（如Import REC）重建导入表，并修正文件头，使其恢复为可执行的状态。

#### 用 ESP 定律定位 OEP
#### 用 Scylla 转储并修复
这种手动脱壳的题目我还没做，基本没什么截图，晚点找点题补补

## TlsCallback
组长我这周比较忙了，我就写了7道题，而且我感觉这些题跟我之前做的还不是很一样有些有点难，感觉太累了，然后这个学习内容就只能放一些学习的截图，但是。都是完整看过并理解了。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795867692187-d43c6e74-673c-439a-88a8-e20cb32debf7.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67835331/1795869719186-e3c83768-49ca-4aa7-b4e8-95638d0742b0.png)

