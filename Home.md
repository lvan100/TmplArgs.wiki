这个小项目展示了一套在C++中使用的模板参数拆分合并技术。

在C++中，根据函数参数个数的不同区分函数重载再常见不过了。也就是说，向下面这样的函数重载在C++中是合法的。<br/>
`int max(int a, int b) { return a>b?a:b; }`<br/>
`int max(int a, int b, int c) { return max(a,b)>max(b,c)?max(a,b):max(b,c); }`
<br/>当我们把这条经验扩展到C++的模板系统时，它仍然是有效的。<br/>
`template<typename T>`<br/>
`void debug(T a, std::string b) { cout<<a<<b; }`<br/>
`template<typename T, typename T1>`<br/>
`void debug(T a, T1 b, std::string c) { cout<<a<<b<<c; }`
<br/>但是当我们进一步将这条经验试图扩展到C++的类模板时，它失效了。也就是说，像下面这样的模板类在C++中是非法的（VC++编译器报告Debug模板参数太多）。
`template<typename _T> struct Debug {`<br/>
`    _T _a;`<br/>
`    Debug(_T a) : _a(a) {}`<br/>
`    void debug(std::string s) { cout<<_a<<s; }`<br/>
`};`<br/>
`template<typename T, typename T1> struct Debug {`<br/>
`    _T _a;`<br/>
`    _T1 _b;`<br/>
`    Debug(_T a, _T1 b) : _a(a), _b(b) {}`<br/>
`    void debug(std::string s) { cout<<_a<<_b<<s; }`<br/>
`};`<br/>
<br/>为了能够让上面的定义在C++中变得合法，我们需要将各自的命名后面加上当前模板参数的个数（这是一般做法）。看起来就像下面这样。<br/>
`template<typename _T> struct Debug0 {`<br/>
`    void debug(_T a,std::string s) { cout<<a<<s; }`<br/>
`};`<br/>
`template<typename T, typename T1> struct Debug1 {`<br/>
`    void debug(_T a,_T1 b,std::string s) { cout<<a<<b<<s; }`<br/>
`};`
<br/>然而，我们真的找不到一种方法能够实现上述意图吗？答案可能是否定的。事实上在C++的模板规则中有这样的一条实现：你可以从一堆看起来一样的模板类中选择一个看起来符合的类然后继承它。也就是说，我们能够实现这样的一种形式：<br/>
`template<typename T> struct Debug : public onestructin( Debug0, Debug1) {};`
<br/>它的实现就需要本文将要介绍的模板参数系统。我认为这种技术的核心在于将函数指针的各部分的类型分开。也就是说，对一个模板类输入如下参数时，<br/>
`Debug<void(int,int)>`
<br/>能够获得如下的事实成立，<br/>
`Debug<void(int,int)> : Debug1<int,int>`
<br/>或者，对一个模板类输入如下参数时，<br/>
`Debug<void(int)>`
<br/>能够获得如下的事实成立，<br/>
`Debug<void(int)> : Debug0<int>`
<br/>客户端可以实现像下面这样的使用体验，<br/>
`Debug<void(int)> a;`<br/>
`a.debug(3,"0");`<br/>
`Debug<void(int,string)> b;`<br/>
`b.debug(3, "4","0");`<br/>