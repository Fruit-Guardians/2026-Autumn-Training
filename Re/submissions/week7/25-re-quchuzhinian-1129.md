### 字节码
#### python
不同版本的python字节码会有区别，这里拿一段python代码举例，这里输出的是**Python3.14**的字节码
```
import dis  
def cal(n):  
    total = 0  
    i = 1  
    while i <= n:  
        if i % 2 == 0:  
            total += i  
        else:  
            total -= i  
        i += 1  
    return total  
if __name__ == "__main__":  
    dis.dis(cal)  
    raw = cal.__code__.co_code
```
vscode已经安装了python解释器，可以直接在控制台输出     
```
  2           RESUME                   0  
  3           LOAD_SMALL_INT           0  
              STORE_FAST               1 (total)  
  4           LOAD_SMALL_INT           1  
              STORE_FAST               2 (i)  
  5   L1:     LOAD_FAST_BORROW_LOAD_FAST_BORROW 32 (i, n)  
              COMPARE_OP              58 (bool(<=))  
              POP_JUMP_IF_FALSE       43 (to L4)  
              NOT_TAKEN  
  6           LOAD_FAST_BORROW         2 (i)  
              LOAD_SMALL_INT           2  
              BINARY_OP                6 (%)  
              LOAD_SMALL_INT           0  
              COMPARE_OP              88 (bool(==))  
              POP_JUMP_IF_FALSE       10 (to L2)  
              NOT_TAKEN  
  7           LOAD_FAST_BORROW_LOAD_FAST_BORROW 18 (total, i)  
              BINARY_OP               13 (+=)  
              STORE_FAST               1 (total)  
              JUMP_FORWARD             8 (to L3)  
  9   L2:     LOAD_FAST_BORROW_LOAD_FAST_BORROW 18 (total, i)  
              BINARY_OP               23 (-=)  
              STORE_FAST               1 (total)  
 10   L3:     LOAD_FAST_BORROW         2 (i)  
              LOAD_SMALL_INT           1  
              BINARY_OP               13 (+=)  
              STORE_FAST               2 (i)  
              JUMP_BACKWARD           48 (to L1)  
 11   L4:     LOAD_FAST_BORROW         1 (total)  
              RETURN_VALUE
```
分析每一处opcode操作码  
RESUME 函数调用入口  
LOAD_SMALL_INT 压入常量  
LOAD_FAST_BORROW 加载  
STORE_FAST 存储  
POP_JUMP_IF_FALSE 如果不满足，向前跳转  
BINARY_OP 执行计算(取模、+=、-=)  
JUMP_FORWARD 先前跳转  
JUMP_BACKWARD 向后跳转  
COMPARE_OP 比较  
除此之外的常见操作码    
COPY i 复制第i个元素压栈  
SWAP i 交换栈元素  
LOAD_ATTR 取对象属性  
STORE_ATTR 给对象属性赋值  
BUILD_LIST 创建列表  
BUILD_MAP 创建字典  
CHECK_EXC_MATCH except 异常匹配  
#### java 
每一个字节opcode的含义是规定好的，这里拿一段java代码举例        
```
public class ceshi {  
    public static int sum(int n) {  
        int s = 0;  
        int i = 1;  
        while (i <= n) {  
            s = s + i;  
            i = i + 1;  
        }  
        return s;  
    }  
    public static void main(String[] args) {  
        int ans = sum(10);  
        if (ans > 40) {  
            System.out.println("大于40");  
        } else {  
            System.out.println("小于等于40");  
        }  
    }  
}
```
保存为.java文件后，先编译javac ceshi.java，得到ceshi.class编译文件，再反汇编javap -c ceshi.class，在终端成功看到了输出结果
![](img/ScreenShot_2026-11-28_150527_847.png)
```
Compiled from "ceshi.java"
public class ceshi {
  public ceshi();
    Code:
         0: aload_0
         1: invokespecial #1                  // Method java/lang/Object."<init>":()V
         4: return
  public static int sum(int);
    Code:
         0: iconst_0
         1: istore_1
         2: iconst_1
         3: istore_2
         4: iload_2
         5: iload_0
         6: if_icmpgt     20
         9: iload_1
        10: iload_2
        11: iadd
        12: istore_1
        13: iload_2
        14: iconst_1
        15: iadd
        16: istore_2
        17: goto          4
        20: iload_1
        21: ireturn
  public static void main(java.lang.String[]);
    Code:
         0: bipush        10
         2: invokestatic  #7                  // Method sum:(I)I
         5: istore_1
         6: iload_1
         7: bipush        40
         9: if_icmple     23
        12: getstatic     #13                 // Field java/lang/System.out:Ljava/io/PrintStream;
        15: ldc           #19                 // String 大于40
        17: invokevirtual #21                 // Method java/io/PrintStream.println:(Ljava/lang/String;)V
        20: goto          31
        23: getstatic     #13                 // Field java/lang/System.out:Ljava/io/PrintStream;
        26: ldc           #27                 // String 小于等于40
        28: invokevirtual #21                 // Method java/io/PrintStream.println:(Ljava/lang/String;)V
        31: return
}
```
分析每一处opcode操作码  
iconst 压栈  
istore 存储  
iload 加载int  
if_icmpgt比较 前>后跳转  
goto 跳转  
ireturn 返回int  
bipush 入栈(单字节）
if_icmple 比较 “前<=后跳转  
ldc 加载常量  
 invokevirtual 调用方法  
除此之外的常见opcode操作码  
irem int取模  
ineg int 取负  
iinc 自增  
new 新建对象  
getfield 获取实例字段  
putfield 设置实例字段  
instanceof 判断类型  
### 解题记录
#### [广东强网杯 2021 个人组]goodpy
打开附件后查看goodpy，发现是python字节码，其实字节码并没有想象中的复杂，重点看**load和binary打头的字节码**就好了，load一般是加载常量，binary一般是各种运算处理     
这里的字节码是Python 2.7字节码，和刚才测试的Python版本不同，字节码会存在区别  
```
 23         269 LOAD_NAME               10 (ord)
            272 LOAD_NAME                8 (tmp)
            275 LOAD_NAME                6 (i)
            278 BINARY_SUBSCR       
            279 CALL_FUNCTION            1
            282 LOAD_CONST              16 (9)
            285 BINARY_SUBTRACT     这里是先ord再减去9
 26         316 LOAD_NAME                8 (tmp)
            319 LOAD_NAME                6 (i)
            322 BINARY_SUBSCR       
            323 LOAD_CONST              17 (51)
            326 BINARY_XOR   这里是与51进行异或
 29         357 LOAD_NAME                8 (tmp)
            360 LOAD_NAME                6 (i)
            363 BINARY_SUBSCR       
            364 LOAD_CONST              18 (8)
            367 BINARY_ADD          这里是加上8
 43         531 LOAD_NAME                6 (i)
            534 LOAD_CONST              19 (7)
            537 BINARY_MODULO       
            538 LOAD_CONST               3 (1)
            541 COMPARE_OP               2 (==)
            562 BINARY_SUBSCR       
            563 LOAD_CONST              20 (119)
            566 INPLACE_XOR         这里是先判断下标模7是否等于1，如果不是就与119进行异或
```
就这样把每一步执行的操作都分析出来就可以了，然后逆序操作还原，但还是不对  
借鉴别人的分析，发现漏分析了一处操作
```
 42         512 SETUP_LOOP              58 (to 573)
            515 LOAD_NAME                4 (range)
            518 LOAD_NAME                1 (a)
            521 CALL_FUNCTION            1
            524 GET_ITER            
        >>  525 FOR_ITER                44 (to 572)
            528 STORE_NAME               6 (i)  前面已经设了tmp数组，且三次下标i并分别减1，减2，减3，这里表示最后三位向前移位，其他位向后顺延
```
![](img/ScreenShot_2026-11-28_213913_916.png)
#### [LitCTF 2025]pickle
下载附件是一个.pinkle文件，pinkle就是使用.dill序列化后的Python函数，查资料发现需要用**python的dis和inspect模块**进行处理，刚开始一直出错，后来发现是python版本不匹配  
先确定是CPython 3.11编译的，使用anaconda**新建一个3.11的环境**，在该环境下处理，得到原始字节码  
```
  5           0 RESUME                   0
  6           2 LOAD_GLOBAL              1 (NULL + input)
             14 LOAD_CONST               1 ('input your flag > ')
             16 PRECALL                  1
             20 CALL                     1
             30 LOAD_METHOD              1 (encode)
             52 PRECALL                  0
             56 CALL                     0
             66 STORE_FAST               0 (user_input)
  8          68 BUILD_LIST               0
             70 STORE_FAST               1 (decrypted)
  9          72 LOAD_GLOBAL              5 (NULL + range)
             84 LOAD_GLOBAL              7 (NULL + len)
             96 LOAD_FAST                0 (user_input)
             98 PRECALL                  1
            102 CALL                     1
            112 PRECALL                  1
            116 CALL                     1
            126 GET_ITER
        >>  128 FOR_ITER                34 (to 198)
            130 STORE_FAST               2 (i)
 10         132 LOAD_FAST                0 (user_input)
            134 LOAD_FAST                2 (i)
            136 BINARY_SUBSCR
            146 LOAD_CONST               2 (6)
            148 BINARY_OP               10 (-)
            152 STORE_FAST               3 (b)
 11         154 LOAD_FAST                1 (decrypted)
            156 LOAD_METHOD              4 (append)
            178 LOAD_FAST                3 (b)
            180 PRECALL                  1
            184 CALL                     1
            194 POP_TOP
            196 JUMP_BACKWARD           35 (to 128)
 13     >>  198 BUILD_LIST               0
            200 LOAD_CONST               3 ((85, 84, 174, 227, 132, 190, 207, 142, 77, 24, 235, 236, 231, 213, 138, 153, 60, 29, 241, 241, 237, 208, 144, 222, 115, 16, 242, 239, 231, 165, 157, 224, 56, 104, 242, 128, 250, 211, 150, 225, 63, 29, 242, 169))
            202 LIST_EXTEND              1
            204 STORE_FAST               4 (fflag)
 14         206 BUILD_LIST               0
            208 LOAD_CONST               4 ((19, 55, 192, 222, 202, 254, 186, 190))
            210 LIST_EXTEND              1
            212 STORE_FAST               5 (key_ints)

 16         214 LOAD_CONST               5 (<code object encrypt ... line 16>)
            216 MAKE_FUNCTION            0
            218 STORE_FAST               6 (encrypt)
 23         220 PUSH_NULL
            222 LOAD_FAST                6 (encrypt)
            224 LOAD_FAST                4 (fflag)
            226 LOAD_FAST                5 (key_ints)
            228 PRECALL                  2
            232 CALL                     2
            242 STORE_FAST               7 (encrypted_flag)
 25         244 LOAD_FAST                1 (decrypted)
            246 LOAD_FAST                7 (encrypted_flag)
            248 COMPARE_OP               2 (==)
            254 POP_JUMP_FORWARD_IF_FALSE    17 (to 290)
 26         256 LOAD_GLOBAL             11 (NULL + print)
            268 LOAD_CONST               6 ('Good job! You made it!')
            270 PRECALL                  1
            274 CALL                     1
            284 POP_TOP
            286 LOAD_CONST               0 (None)
            288 RETURN_VALUE
 28     >>  290 LOAD_GLOBAL             11 (NULL + print)
            302 LOAD_CONST               7 ("Nah, don't give up!")
            304 PRECALL                  1
            308 CALL                     1
            318 POP_TOP
            320 LOAD_CONST               0 (None)
            322 RETURN_VALUE
```
```
 16           0 RESUME                   0
 17           2 BUILD_LIST               0
              4 STORE_FAST               2 (result)
 18           6 LOAD_GLOBAL              1 (NULL + range)
             18 LOAD_GLOBAL              3 (NULL + len)
             30 LOAD_FAST                0 (flag_bytes)
             32 PRECALL                  1
             36 CALL                     1
             46 PRECALL                  1
             50 CALL                     1
             60 GET_ITER
        >>   62 FOR_ITER                56 (to 176)
             64 STORE_FAST               3 (i)
 19          66 LOAD_FAST                0 (flag_bytes)
             68 LOAD_FAST                3 (i)
             70 BINARY_SUBSCR
             80 LOAD_FAST                1 (key)
             82 LOAD_FAST                3 (i)
             84 LOAD_GLOBAL              3 (NULL + len)
             96 LOAD_FAST                1 (key)
             98 PRECALL                  1
            102 CALL                     1
            112 BINARY_OP                6 (%)
            116 BINARY_SUBSCR
            126 BINARY_OP               12 (^)
            130 STORE_FAST               4 (b)
 20         132 LOAD_FAST                2 (result)
            134 LOAD_METHOD              2 (append)
            156 LOAD_FAST                4 (b)
            158 PRECALL                  1
            162 CALL                     1
            172 POP_TOP
            174 JUMP_BACKWARD           57 (to 62)
 21     >>  176 LOAD_FAST                2 (result)
            178 RETURN_VALUE
```
首先从13,14里找到两个数组  fflag = [85, 84, 174, 227, 132, 190, 207, 142, 77, 24, 235, 236, 231, 213, 138, 153,
         60, 29, 241, 241, 237, 208, 144, 222, 115, 16, 242, 239, 231, 165, 157, 224,
         56, 104, 242, 128, 250, 211, 150, 225, 63, 29, 242, 169]
key_ints = [19, 55, 192, 222, 202, 254, 186, 190]
再找运算操作  
**从18,19,20及其注释能推出是逐字节异或操作，形成一个新的数组encrypted_flag
从25能推出是decrypted与encrypted_flag比较，相等则成功  
从10,11能推出用户输入就是decrypted，并且进行了减去6的操作**    
得到所有操作的信息就能逆向求解  
![](img/ScreenShot_2026-11-29_145026_430.png)
#### [SWPUCTF 2025 秋季新生赛]ez_tea
IDA打开后，似乎找不到函数的位置，先shift F12寻找关键字，发现有一个wrong，在IDAview里选中它选择**交叉引用**(Ctrl+X)找到对应的函数
![](img/ScreenShot_2026-11-27_165641_962.png)
直接调试发现出现弹窗了，那么需要找到**写入弹窗**的函数，这里没有关键字只能一个一个反编译
![](img/ScreenShot_2026-11-27_170232_441.png)
找到这个函数后，还是Ctrl+X交叉引用寻找调用调它的函数，在对应函数里**找有关退出的机器指令，一共三处，把这三处指令全部nop掉**
![](img/ScreenShot_2026-11-27_170446_438.png)
跑过反调试后，IDA 函数窗口里出现了之前没识别出的函数，说明程序已进入正常执行流程  
**sub_7EF658DC1483**是主函数，里面的**sub_7FF65BDC38B0**函数是tea加密,还有一个独立的函数**sub_7FF65BDC3320**是字符偏移
![](img/ScreenShot_2026-11-27_174728_958.png)
![](img/ScreenShot_2026-11-27_174820_561.png)
byte_7FF65BDD0000是密文，而密钥我怎么都找不到。看了别的题解才发现需要**动态调试**:
![](img/ScreenShot_2026-11-27_172733_787.png)
**在sub_7EF658DC1483主函数Ctrl+X交叉引用，选第二处交叉引用，v6 = sub_7FF65BDC143D(a1: v5)下断点，跟踪v6的值,调试页面的v6即为密钥**
据此进行tea解密和字符偏移，注意循环次数和字符偏移的执行顺序
```
#include <stdio.h>  
#include <stdint.h>  
#include <string.h>  
void decrypt(uint32_t rounds, uint32_t v[2], uint32_t const key[4])  
{  
    uint32_t v0 = v[0], v1 = v[1];  
    uint32_t delta = 0x0D000721;  
    uint32_t sum = delta * rounds;  
    for (uint32_t i = 0; i < rounds; i++)  
    {  
        v1 -= ((v0 >> 5) ^ (key[((sum >> 11) ^ 1) & 3] + (v0 << 4)));  
        v0 -= ((v1 >> 5) ^ (key[(sum >> 11) & 3] + (v1 << 4)));  
        sum -= delta;  
    }  
    v[0] = v0;v[1] = v1;  
}  
void string(uint8_t *buf)  
{  
    int len = strlen((char*)buf);  
    if (len % 2)  
    {  
        for (int i = 0; i < len; i++)  
            buf[i] -= 2;  
    }  
    else  
    {  
        for (int i = 0; i < len; i += 2)  
        {  
            buf[i]   ^= 0x72;  
            buf[i+1] ^= 0x02;  
            buf[i]   -= 1;  
            buf[i+1] += 2;  
        }  
    }  
}  
int main()  
{  
    uint8_t enc[] = {  
        0xE8, 0x1C, 0xEB, 0xDD, 0x91, 0x66, 0x69, 0x46,  
        0xFD, 0xF5, 0xBA, 0x47, 0xED, 0x25, 0xB6, 0x73,  
        0x99, 0xC4, 0x3D, 0xFD, 0xFB, 0x7E, 0x9E, 0x01,  
        0x40, 0x73, 0xF8, 0x9B, 0xB4, 0x48, 0x8B, 0xF2,  
        0x5A, 0xBE, 0x7F, 0xC0, 0x6E, 0xBE, 0x40, 0xD2,  
        0x6B, 0xFF, 0x91, 0xB0, 0xF8, 0x0B, 0x0F, 0x7D  
    };  
    uint32_t key[4] = {0x36433331,0x45344537,0x33314534,0x32373137};  
    uint8_t res[49] = {0};  
    uint32_t tmp[2];  
    for (int i = 0; i < 48; i += 8)  
    {  
        tmp[0] = *(uint32_t*)(enc + i);    
        tmp[1] = *(uint32_t*)(enc + i + 4);    
        decrypt(32, tmp, key);    
        memcpy(res + i, tmp, 8);     
    }    
    res[48] = 0;  
    string(res);  
    printf("%s\n", res);    
    return 0;   
}
```
#### [GWCTF 2019]babyvm
在主函数sub_CD1里发现有好几处操作，程序自己实现了一个字节码解释器（VM）。函数本身定义了一个字节码，unk_202060存放了操作码  
在ida view里查看unk_202060，发现它的**字节范围是从0x2060到0x229e**，还有好几个操作码  
![](img/ScreenShot_2026-11-27_203033_427.png)  
每一个操作码执行的操作对应一个函数，需要**翻译**每一步操作  
0xf1 应该是mov操作，每条指令长度不同：mov 类 6 字节，其余 1 字节   
![](img/ScreenShot_2026-11-27_203039_689.png)
0xf2 异或操作R0=R0^R1  
![](img/ScreenShot_2026-11-27_203056_028.png)
0xf5 读取21长度的flag  
![](img/ScreenShot_2026-11-27_203104_918.png)
0xf4 不操作  
0xf7 乘法操作R0=R0乘以R3  
![](img/ScreenShot_2026-11-27_203129_292.png)
0xf8 交换操作 R1，R0互换  
![](img/ScreenShot_2026-11-27_203136_990.png)
0xf6 线性计算 R0=R2+2R1+3R0  
![](img/ScreenShot_2026-11-27_203143_278.png)
现在需要写代码获取整个sub_CD1对应的字节码，这里借鉴了别人的题解  
**offset就是对应字节的位置，binascii.b2a_hex是转化为十六进制字符串，前面一段的意思就是读取0x2060到0x229e的所有数据 
存在文件偏移，此处0x2060 对应 VA0x202060 ，arr存放字节码数组，result存放反汇编文本，R0,R1,R2都是寄存器**    
```
import binascii   
fd = open("C:/Users/15327/Desktop/addition_file/babyvm.exe", "rb")  
arr = []  
offset = 0x2060  
while offset <= 0x229e:  
    fd.seek(offset)  
    fr = fd.read(1)  
    arr.append(int(binascii.b2a_hex(fr).decode('utf-8'),16))  
    offset += 1  
result = ""  
i = 0  
while i < len(arr):  
    if arr[i] == 0xf1:  
        if arr[i + 1] == 0xE1:  
            result += "{0} mov R0 flag[{1}]\n".format(i, arr[i + 2])  
        elif arr[i + 1] == 0xE2:  
            result += "{0} mov R1 flag[{1}]\n".format(i, arr[i + 2])  
        elif arr[i + 1] == 0xE3:  
            result += "{0} mov R2 flag[{1}]\n".format(i, arr[i + 2])  
        elif arr[i + 1] == 0xE4:  
            result += "{0} mov flag[{1}] R0\n".format(i, arr[i + 2])  
        elif arr[i + 1] == 0xE5:  
            result += "{0} mov R3 flag[{1}]\n".format(i, arr[i + 2])  
        elif arr[i + 1] == 0xE7:  
            result += "{0} mov flag[{1}] R1\n".format(i, arr[i + 2])  
        i = i + 6  
    elif arr[i] == 0xf2:  
        result += "{0} xor R0 R1\n".format(i)  
        i += 1  
    elif arr[i] == 0xf5:  
        result += "{0} read flag 21\n".format(i)  
        i += 1  
    elif arr[i] == 0xf4:  
        i += 1  
    elif arr[i] == 0xf7:  
        result += "{0} mul R0 R3\n".format(i)  
        i += 1  
    elif arr[i] == 0xf8:  
        result += "{0} swap R0 R1\n".format(i)  
        i += 1  
    elif arr[i] == 0xf6:  
        result += "{0} mov R0 R2+2*R1+3*R0\n".format(i)  
        i += 1  
    else:  
        i += 1  
with open(r"D:\babyvm.txt", "w", encoding="utf-8") as f:
    f.write(result)
```
在D:babyvm.txt成功获取字节码  
![](img/ScreenShot_2026-11-27_203247_398.png)  
解读字节码，这里有两段read flag，**只有后一段是和flag长度相符合的**  
**字节码的含义是13,19下标互换，14,18下标互换,15,17下标互换       
6下标=8下标+2乘以7下标+3乘以6下标，整体乘以12下标     
7下标=9下标+2乘以8下标+3乘以7下标，整体乘以12下标   
8下标=10下标+2乘以9下标+3乘以8下标，整体乘以12下标**  
真正的校验是sub_F00位置，byte_202020是密文  
![](img/ScreenShot_2026-11-27_203438_213.png)
根据前面的字节码进行解密，注意暴力枚举时i的范围必须是ASCII值的范围
```
re=[105, 69, 42, 55, 9, 23, 197, 11, 92, 114, 51, 118, 51, 33, 116, 49, 95, 51, 115, 114]  
flag = []  
for i in range(20):  
    flag.append(0)  
flag[11] = re[11]  
flag[12] = re[12]  
flag[13] = re[19]  
flag[14] = re[18]  
flag[15] = re[17]  
flag[16] = re[16]  
flag[17] = re[15]  
flag[18] = re[14]  
flag[19] = re[13]  
flag[9] = re[9]  
flag[10] = re[10]  
for i in range(128):
    if re[8] == ((i * 3 + flag[9] * 2 + flag[10]) * flag[12]) & 0xff:  
        flag[8] = i  
        for j in range(128):  
            if re[7] == ((j * 3 + flag[8] * 2 + flag[9]) * flag[12]) & 0xff:  
                flag[7] = j  
                for k in range(128):  
                    if re[6] == ((k * 3 + flag[7] * 2 + flag[8]) * flag[12]) & 0xff:  
                        flag[6] = k  
flag[5] = re[5] ^ flag[6]  
flag[4] = re[4] ^ flag[5]  
flag[3] = re[3] ^ flag[4]  
flag[2] = re[2] ^ flag[3]
flag[1] = re[1] ^ flag[2]
flag[0] = re[0] ^ flag[1]
value = ""
for i in flag:
    value += chr(i)
print(value)
```
