# WP

---

## 一、本周目标与收获

- **D1 环境 + 编译链路**：装好 gcc / UPX / uv，跑通「源码 → exe」，第一次看见 exe 里的 `MZ` 和字符串
- **D2 IDA 基本操作**：学会 `Shift+F12` 找字符串、`X` 追引用、`F5` 看伪代码，能从字符串反推到判断逻辑
- **D3 汇编**：读懂寄存器、Win64 调用约定、栈帧结构、`cmp` + `jcc` 的跳转含义
- **D4 PE 结构**：手工在文件里找到 `MZ`、`e_lfanew` 和节表，知道 `.text` / `.rdata` / `.data` 各装什么
- **D5 加壳与 Patch**：用 UPX 加壳脱壳，看清 `UPX0` 的破绽，并用字节级 patch 绕过校验
- **D6 Python 逆向脚本**：hex 与 bytes 互转、异或、大小端、切片、PKCS7 填充
- **D7 做题 + 复习**：4 道自编练习题做完，平台题开了个头

---

## 二、环境与依赖

全部为便携式安装，没有改动系统环境。

- **GCC（MinGW-W64 UCRT）16.2.0**：编译 C 源码、生成汇编
- **IDA Free 9.5**：反汇编 + F5 反编译（x64 插件可用）
- **Detect It Easy (DIE) 3.10**：判断文件类型、位数、是否加壳
- **UPX 5.3.0**：加壳 / 脱壳
- **Python 3.15.0rc3**：写还原脚本（只用标准库）

gcc 关键用法：

```powershell
gcc test.c -O0 -g -o test_debug.exe     # 不优化 + 保留调试信息
gcc test.c -O2 -o test_release.exe      # 优化
gcc test.c -S -o test_O0.s              # 只到汇编（-S 决定停在哪一站）
gcc test.c -O2 -S -o test_O2.s
```

---

## 三、核心知识

### 3.1 编译链路与三个参数

`gcc` 把源码分四站处理：`-E` → `.i`（预处理）、`-S` → `.s`（汇编）、`-c` → `.o`（目标文件）、不带参数 → `.exe`（链接）。

三个容易混的参数：

- `-o` 管**输出文件名**（小写 o，output）
- `-O` 管**优化等级**（大写 O，Optimization）
- `-S` 管**停在哪一站**（大写 S）

**踩坑**：写成 `gcc test.c -o0 o0.s` 会报 `can't open o0.s for reading`，因为 `-o0` 被解析成「输出文件名叫 `0`」；写成 `-02`（数字零）会报 `unrecognized command-line option '-02'`。另外 **gcc 不看扩展名**，`-o o0.s` 也会真的生成一个 exe。

`-O0` 与 `-O2` 的差别（同一份源码实测）：汇编 190 行 → 100 行，`check`、`sum_array` 两个函数被**内联**吃掉，`strlen("re_start_2024")` 被**常量折叠**成 `cmp rax, 0xD`（13 = 字符串长度），数组求和被**循环展开**成常数 15。但两个程序输出完全一致 —— **优化不改变行为，只改变写法**。

### 3.2 汇编

**寄存器**：x64 有 16 个通用寄存器（`rax rbx rcx rdx rsi rdi rbp rsp r8~r15`），每个 8 字节；`eax`/`ax`/`al` 分别是 `rax` 的低 32/16/8 位。

**调用约定（Win64）**：第 1~4 个整数参数依次放 `rcx`、`rdx`、`r8`、`r9`，第 5 个起走栈；返回值在 `rax`。所以看一个函数调用，先看 `rcx`/`rdx` 最后被写成了什么。

**栈帧**：函数开头 `push rbp; mov rbp,rsp; sub rsp,N` 是「搭工作台」，结尾 `add rsp,N; pop rbp; ret` 是「拆工作台」。局部变量一律是 `[rbp-0x8]` 这种**负偏移**；`[rbp+0x10]`、`[rbp+0x20]` 这种正偏移是参数或调用者的地盘（影子空间）。

**控制流**：`cmp a,b` 做减法只置标志位（相等时 ZF=1），`jz`≡`je`、`jnz`≡`jne`、`jmp` 无条件；`jg/jl` 按有符号比较，`ja/jb` 按无符号比较。注意编译器习惯**条件反转**：把「相等就跳过错误处理」写成 `cmp` + `je 跳过`。

### 3.3 PE 结构与壳

PE 文件五层：`DOS Header`（开头 `4D 5A` = `MZ`）→ `DOS Stub`（`This program cannot be run in DOS mode.`）→ `NT Header`（签名 `50 45 00 00` = `PE\0\0`）→ `Section Table`（每节 40 字节）→ `Sections`。

关键字段 `e_lfanew`（文件偏移 `0x3C` 处的 4 字节）= NT 头位置；节表起始 = `e_lfanew + 24 + 可选头大小`。本机样本实测：`e_lfanew = 0x80`、节数 18、可选头 `0xF0`、节表 `0x188`。

常见节：`.text` 机器码（可执行）、`.rdata` 只读常量（如 `"re_start_2024"`）、`.data` 已初始化全局变量、`.bss` 未初始化、`.idata` 导入表、`.rsrc` 资源。

**加壳**（UPX 实测）：`upx -o hello_packed.exe hello.exe` → `63014 -> 45094 (71.56%)`。判壳五条证据：节数 18→3、节名变成 `UPX0`/`UPX1`、`UPX0` 的 `RawSize = 0`（声明 80 KB 内存但文件里一字节都没有）、入口点从 `0x105F` 变成 `0x17320`（落到最后一节）、`.text` 消失。

**脱壳**：`upx -d hello_packed.exe -o hello_unpacked.exe` → `63014 <- 45094`。注意脱壳**不保证逐字节还原**：实测原文件与脱壳文件有 89 字节不同（6 字节文件头里的 CheckSum 和 IAT 目录、83 字节节内修补），所以验收标准应该是「程序能跑且行为一致 + 节表恢复正常 + IDA 能正常反编译」，而不是哈希相同。

**节外数据（overlay）**：文件最后一个节之后还有 33318 字节，实测是 **COFF 符号表（1473 条 × 18 字节）+ 字符串表**。IDA 里能看到 `sum_array`/`check`/`main` 这些名字就是靠它；`strip` 能删掉它而程序照跑；它也是 CTF 里藏 flag、恶意软件藏载荷的常用位置。

### 3.4 Python 还原脚本

```python
data = bytes.fromhex("78563412")          # hex 字符串 → 字节
data.hex()                                # 字节 → hex 字符串
bytes(x ^ 0x2A for x in data)             # 单字节异或（A^B^B == A，可逆）
int.from_bytes(data[0:4], "little")       # 小端拼成本机整数
(0x12345678).to_bytes(4, "little").hex()  # 反向：整数 → 小端字节
```

要点：`-1` 是「反方向」；小端 = 低位字节放低地址（x86 就是小端）；切片 `data[0:4]` 是「含起不含止」；`to_bytes` 长度不够会报 `OverflowError`（C 是静默截断）；PKCS7 填充规则是补 `n` 个值为 `n` 的字节，正好满块时补 `0x10` 个 `0x10`。

---

## 四、实战一：把 25 行汇编还原成 C

样本 `check` 函数（`-O0 -g`，地址 `0x1400017ad`）：

```asm
1400017ad  push rbp
1400017ae  push rbx
1400017af  sub  rsp, 0x38
1400017b3  lea  rbp, [rsp+0x30]
1400017b8  mov  [rbp+0x20], rcx          ; 保存参数 input
1400017bc  lea  rax, [rip+0x388d]        ; "re_start_2024"
1400017c3  mov  [rbp-0x8], rax           ; 保存 secret
1400017c7  mov  rax, [rbp+0x20]
1400017cb  mov  rcx, rax
1400017ce  call strlen                   ; strlen(input)
1400017d3  mov  rbx, rax                 ; 长度存 rbx（rax 会被下次调用覆盖）
1400017d6  mov  rax, [rbp-0x8]
1400017da  mov  rcx, rax
1400017dd  call strlen                   ; strlen(secret)
1400017e2  cmp  rbx, rax
1400017e5  je   1400017ee               ; 长度相等 → 跳到 strcmp
1400017e7  mov  eax, 0
1400017ec  jmp  140001806               ; 长度不等 → 直接返回 0
1400017ee  mov  rdx, [rbp-0x8]
1400017f2  mov  rax, [rbp+0x20]
1400017f6  mov  rcx, rax
1400017f9  call strcmp                   ; strcmp(input, secret)
1400017fe  test eax, eax
140001800  sete al                      ; 结果为 0（相等）则 al=1
140001803  movzx eax, al                ; 变成干净的 0/1
140001806  add  rsp, 0x38
14000180a  pop  rbx
14000180b  pop  rbp
14000180c  ret
```

还原出的 C：

```c
int check(const char *input) {
    const char *secret = "re_start_2024";
    if (strlen(input) != strlen(secret))
        return 0;
    return strcmp(input, secret) == 0;
}
```

**这段是本星期最重要的成果**：它证明「先比长度、再比内容」是校验函数的标准形状；也解释了 `strcmp` 相等时返回 0，所以要靠 `sete` 把「等于 0」变成「返回 1」。

---

## 五、实战二：字节级 Patch 绕过校验

目标：让任意输入都通过。原指令：

```asm
140001909  call check        ; E8 9F FE FF FF
```

改成 `mov eax,1`：

```asm
140001909  mov  eax, 1       ; B8 01 00 00 00
```

两条指令都是 5 字节，**Patch 铁律：替换指令必须等长**，否则后面所有指令错位。

文件偏移换算：`.text` 的 `VirtualAddress = 0x1000`、`PointerToRawData = 0x600`，所以

```
文件偏移 = 0x600 + (0x1909 - 0x1000) = 0xF09
```

补丁脚本（先复制，不要直接改原文件）：

```powershell
Copy-Item .\test_debug.exe .\test_patched.exe
$b = [IO.File]::ReadAllBytes("D:\...\test_patched.exe")
$b[0xF09] = 0xB8; $b[0xF0A] = 0x01; $b[0xF0B] = 0x00; $b[0xF0C] = 0x00; $b[0xF0D] = 0x00
[IO.File]::WriteAllBytes("D:\...\test_patched.exe", $b)
```

结果：原本必须是 13 字节 `re_start_2024` 才能通过，打补丁后输入 4 个字符 `7891` 也输出 `correct` —— 说明整个 `check`（包括长度检查）根本没执行。

---

## 六、实战三：四道练习题（叫dsh出的）

四道题分别对应四种真实场景：符号齐全、函数被内联、符号被 strip、逻辑分前后两段。

- **ch1**（`-O0 -g`，符号齐全）：校验 `(s[i] ^ 0x3C) == enc[i]`，长度 16，flag 是 `flag{easy_re_01}`
- **ch2**（`-O2`，`check` 被内联）：校验 `((s[i] + 3) & 0xFF) ^ 0x5A == enc[i]`，长度 15，flag 是 `flag{mid_02_ok}`
- **ch3**（`-O2 -s`，符号被 strip）：校验 `sbox[(s[i] ^ 0x21)] == enc[i]`，其中 `sbox[i]=(i*7+13)&0xFF`，长度 13，flag 是 `flag{hard_03}`
- **ch4**（`-O2 -s`，前后两段逻辑）：前 10 字节走 `((s[i]+0x11)&0xFF)^0x5C`，后 10 字节走 `((s[i]^0x27)+0x0D)&0xFF`，长度 20，flag 是 `flag{ch4_final_okay}`

以 ch1 为例的还原脚本：

```python
enc = bytes.fromhex("5A505D5B47595D4F45634E59630C0D41")
print(bytes(b ^ 0x3C for b in enc).decode())   # flag{easy_re_01}
```

做题时用的固定流程是：

1. DIE 判断是不是 PE、多少位、有没有加壳
2. 先跑一次，看提示语和输出
3. `Shift+F12` 找 `please input` / `correct` / `wrong`
4. 在关键字符串上按 `X` 追引用，落到判断函数
5. `F5` 读伪代码，读不懂就 `Tab` 切汇编看 `cmp` + `jcc`
6. 写 Python 逆运算，或直接 patch 掉判断

平台题方面，开始做 NSSCTF 的 `[SWPUCTF 2021 新生赛] re1`，目前已完成「跑起来、拿到提示语 `please put your flag:`」这一步，静态分析还没做完。

---

## 七、遇到的问题

1. `无法将"gcc"项识别为 cmdlet` —— 装完工具后 PATH 没重新加载，关掉终端重开就好了
2. `无法将"hello.exe"项识别…` —— PowerShell 不从当前目录加载命令，要写成 `.\hello.exe`
3. `can't open o0.s for reading` —— `-o0` 被当成「输出名 0」，应该用 `-o 0.s` 加 `-S`
4. `unrecognized command-line option '-02'` —— 把字母 O 敲成了数字 0，应该是 `-O0` / `-O2`
5. `cd : 无法将"cd"项识别` —— 行首混进了不可见字符，删掉重敲，看 `~~~` 指的位置
6. DIE 报 `Packer detected[Strange overlay]` —— `-g` 产生的节外符号表被误判，看行首有没有 `(Heur)`，有就是猜的

---

## 八、参考文章

- `re技术文档.pdf`
- 汇编语言与逆向工程入门指南
- PE 文件结构解析：<https://blog.csdn.net/freeking101/article/details/102752048>
- IDA 使用入门：<https://blog.csdn.net/qq_38851536/article/details/105695422>
- 逆向常见加密算法识别：<https://blog.csdn.net/2501_93430765/article/details/160916883>
- Detect It Easy：<https://github.com/horsicq/Detect-It-Easy>
- UPX：<https://upx.github.io/>

---

## 九、下周计划

1. 完成 NSSCTF re1 的静态分析并提交 flag
2. 独立做几道题
3. 学花指令（技术文档 p9）：识别 `jmp` 套 `jmp`、`call` 后跟垃圾字节、无效条件跳转
4. 补动态调试入门：IDA 远程调试 / x64dbg，学会在 `strcmp` 处下断点看两个参数
