## 脚本使用方法：  
1. 由于现在还是个半成品，所以容错能力比较查，参数传递比较脆弱，对测试用例的格式要求比较严格。
2. 测试用例需要成组出现，放在一个文件夹中，每组必须包含原图，正确文本，识别文本三者，其它的无所谓。三者命名格式需要如下所示：
![命名格式](http://upload-images.jianshu.io/upload_images/6969696-cea700d0fc95856f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)  
也就是说三者 **前面相同** ，尾缀分别是 **.jpg，.txt，_result.txt** ,之前发现中英文测试用例的命名混乱，我写了个脚本都统一了，以后就按这个格式来。（使用中，_result前面多了一个"."符号，导致程序运行错误，仔细看一下文件名）  
3. 编码统一为utf-8无bom格式。  
4. 向脚本传入参数：测试用例们所在路径，即可运行得到html文件。  
5. 最终一组结果如下图所示：  

![执行结果_全部网页html文件列表](http://upload-images.jianshu.io/upload_images/6969696-b055ed1b1924deda.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)  

 **值得注意的是，写网页的时候调用了几个js的库，为了网页的美观，不要只单独把html文件拷走，上面的三个文件夹不要忘了。**   
脚本使用python3.6开发，对硬件没有特殊要求。考虑到python2.7糟糕的中文编码处理能力，进而使用了python3.6，之前使用python2.7的同学，可能要升级一下自己解释器。

### 需要配置的库
python：除numpy以外，其余均为python自带库，其实numpy库也可以省掉，代码中进行矩阵计算使用该库比较方便，其实完全可以用[ ]代替。  
前端：拷走文件就可以，不需要再配置。  

## 代码说明：
### 数据计算模块，总计七个类，分别是：
 **1. LevenshteinDistance，编辑距离相关类。这个类对结果的影响不大，计算了一个编辑距离提供参考，如果不需要该参数，可以删掉该类。**   
  有功能函数：  

  1.1 _lev_dp(self) 求解编辑距离的动态规划矩阵  
  1.2 lev_dis(self) 获取编辑距离  
  1.3 get_num(self) 获取匹配字符长度，效果比较差，所获结果不完整。  

 **2.  LCS，最长子序列相关类，这个类是计算核心。**   
有功能函数：  

2.1 _get_matrix()  构建动态规划矩阵，建议用c语言重写，做过测试，c重写后速度提升近100倍  
2.2  _get_one_lcs_from_matrix(self): 回溯最长子序列，返回子序列元素在原串中的下标集合  
2.3   _to_span(self, s, arg): 文本段，按照是否匹配的标准，分别封装成为相应的<span>标签的形式，span标签在html中被用来组合文档中的行内元素
2.4  get_lcs_span(self)  获取网页span标签拼接值  

 **3. DiffLib，完型匹配相关类。使用difflib库求解匹配序列，使用这种方法优势在于，可以仔细标记操作过程，但是不能保证公共序列最长。这个类没有使用，先留着吧，万一有用呢**   
有功能函数：  

3.1 _difflib_leven(self): 调用difflib库，拿到匹配序列  
3.2 get_span_all(self): 拼接span结果, 结果中不仅包括匹配与否， 还包括了经过怎么样的插入，删除，替换操作才能完成两个字符串的转化，步骤清晰  
3.3 get_span(self): 拼接span结果, 包括两个字符串匹配与否  

 **4. getStr，从文本中读取数据存为字符串。**   
有全局变量 table_full_to_semiangle，用以全角字符转半角，其后函数中可以调用  
有功能函数：  

4.1 getStrStandard(self)  读取标准答案内容  
4.2  getStrResult(self)  读取识别结果内容  


 **5.  getFileName，扫描文件名。**   
有功能函数：  

5.1 eachName(self) 扫描所有文件路径，按jpg, txt, result.txt顺序按组存取。  

 **6.   Parameter，汇总计算了所有需要传入html中的参数，这是最终结果类。**   
定义：准确率=正确的字符数 / 识别出来的字符数 ；召回率= 正确的字符数 / 原文的字符数；  
整合所有参数，包括：  
+ 原图文本长度：len(str1)
+ 识别文本长度：len(str2)
+ 最大匹配长度：match_len
+ 最小编辑距离：ld_len
+ 准确率：accu
+ 召回率：recall
+ F值：F_val
+ 原图路径:img_path
+ 渲染标注了不同颜色（绿的为匹配，红的为误码）的文本（span标签集）：span_text_lcs  
所有参数：以列表形式返回所有参数。  
**每个参数对应一个get函数，注释有标注，不再赘述。**   

**7. GetAllParameter，根据传入路径，调用 Parameter，计算该路径下所有用例的参数并返回。**   

### HTML模板，总计一个类：
 **8.WriteHtml，生成html文件类。提供了all，sub，error三个html模板，可以根据需要填入参数，生成：**   
_总表页，各个用例的单独页，与报错页。_  
有三个功能函数，分别对应三个html模板。  

运行效果截图:  

![首页_评测集的全部结果](http://upload-images.jianshu.io/upload_images/6969696-af28ee4a4f801d3b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)  
  

![单个图片的评测详情页_英文](http://upload-images.jianshu.io/upload_images/6969696-76c736126827820a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)  
  

![单个图片的评测详情页_中文](http://upload-images.jianshu.io/upload_images/6969696-48b3dcb8baeaa7d2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)  