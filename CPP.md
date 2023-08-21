# **C++调试**

valgrind memcheck

gperftools

gdb

attach, detach, quit

core\_dump路径： /etc/sysctl.conf kernel.core\_pattern=...

gdb until n 执行到第n行

watch address 地址内存值修改时停下

display 单步时显示最新值

打印长度修改为不限制 set print elements 0

锁定当前线程 set scheduler\_locking on

多进程fork时跟踪子进程 attach/set follow\_fork child  
  

# **C++准则**
  
尽可能使用const,enum。

确定对象被使用前已先被初始化

若不想使用编译器自动生成的函数，明确拒绝。将相应的成员函数声明为private并且不予实现，使用Uncopyable

多态基类声明virtual析构函数

别让异常逃离析构函数。让用户自己用时间来处理自己抛出的异常，从而达到不会因为析构函数抛出异常而导致出现不明的行为。

不在构造和析构过程中调用virtual函数。这类调用从不下降至派生类

赋值操作符返回一个 reference to *this。

在operator= 中处理 “自我赋值”

避免使用隐式类型转换。隐式构造和出现非预期结果。

复制对象时考虑每一个成员

以对象管理资源，使用RAII对象，注意copy行为

资源管理类中提供对原始资源的访问，注意可能的隐式转换。

成对使用new和delete时要采用相同形式。new / delete, new [] / delete []。

用独立语句将new的对象置入智能指针。初始化构造使用 make_shared 异常安全，而使用指针接管内部信息不是连续的，对局部性缓存不友好。  

让接口容易被正确使用，不易被误用。

非内置类型用 pass-by-reference-to-const 替换 pass-by-value。前者通常比较高效，并可避免对象切割问题(派生类对象)。

必须返回对象时，别妄想返回其reference。

将成员变量声明为private，赋予客户访问数据的一致性、可细微划分访问控制、允诺约束条件获得保证

尽可能用non-member、non-friend替换member函数

当std::swap对你的类型效率不高时，提供一个swap成员函数，并确定这个函数不抛出异常。为“用户定义类型”进行std template全特化是好的，但千万不要尝试在std内加入某些对std而言全新的东西

尽可能延后变量定义式的出现，这样可以增加程序的清晰度并改善程序效率。

尽量避免转型，特别是在注重效率的代码中的dynamic_cast，尤其是子类到父类的动态转换，父类dynamic_cast到子类性能影响较小。如果有个设计需要转型动作，试着发展无需转型的替代设计。  

使用C++style（新式）转型，不要使用旧式转型。如果转型是必要的，试着将它隐藏于某个函数背后。客户随后可以调用该函数，而不需要将转型放进他们自己的代码中。

避免返回handle（包括reference、指针、迭代器）指向对象内部。遵守这个封装性，帮助const成员函数的行为像个const，将发生悬挂资源的可能性降至最低。

考虑异常安全，泄漏资源和数据安全保证，如果函数失败，程序恢复到调用函数之前的状态。

inline只是一种申请，编译器会根据具体情况来决定一个函数是否可以是inline，递归函数、virtual函数、代码较多的函数，即使你声明了inline关键字，编译器也不会将此类函数视为inline的函数。

编译依存关系降低至最低。使用前置声明，Interface class。

确保public继承是is-a关系。

注意和尽量避免子类同名名称覆盖问题。

考虑virtual函数以外的选择。Template Method，function。

不要重新定义继承来的non-virtual函数。non-virtual在实现上是静态绑定的，调用父类还是子类的函数完全取决于指针或者对象的类型。在子类重定义non-virtual时，父类的相同的函数是不会被覆盖的。

不要重新定义重写函数（virtual）的默认参数。

类与类之间的组合关系。

多重继承和菱形继承。

类的继承和模板都支持接口和多态。用继承实现的多态属于运行期多态、模板实现的多态则是编译期多态。

typename。在声明template参数时，class和typename可互换。typename还有一个用处是告诉编译期某一个嵌套从属类型是类型，最典型的就是STL中容器的迭代器类型。

当一个类的基类包含模板参数时，需要通过this->的方式调用基类内的函数。

将与template参数无关的代码抽离到模板外，降低代码膨胀。

运用成员函数模板接受所有兼容类型

利用traits编程技巧，iterator_category和函数重载，译期就决定调用相应的函数。

定制new和delete。set_new_handler 设置异常处理函数。写了placement new也要写placement delete。

不要轻忽编译器的警告。

指针可以null，引用需要初始化。必须指向一个对象并且不想改变其指向时应使用引用。

不要对数组使用多态。对象大小不正确导致地址偏移出问题。

避免无用的缺省构造函数，减少使用错误可能。

谨慎定义类型转换函数，产生隐式转换。构造函数尽可能用explicit。

自增、自减操作符前缀形式与后缀形式，尽可能地使用前缀效率较高。

不要重载 ‘&&’ ,  ‘||’ ,或 ‘,’ 。

operator new 和 placement new 作用。

在构造函数中防止异常时的资源泄漏，析构函数来释放资源。

禁止异常信息传递到析构函数外，确保析构函数总能完成相应的所有事情。

用引用捕获异常。

异常处理的系统开销。记录大量信息:无论执行到什么地方，必须能够识别出如果在此处抛出异常的话，将要被释放哪一个对象。为了减少开销，应该避免使用无用的try块。

牢记80-20准则。大约20%的代码使用了80%的程序资源，大约20%的代码耗用了大约80%的运行时间。

考虑使用惰性计算(lazy evaluation)，改善性能。over-eager evaluation 和 lazy evaluation 的选择。

ROV 完成返回值优化。通过使用函数的return 位置（或者在函数被调用位置用一个对象来替代）来消除局部临时对象。

通过重载避免隐式类型转换。

用运算符的赋值形式(op=)取代其单独形式(op)。如 operator+= 取代 operator+ 。

RTTI被设计为在类的vtbl基础上实现。

限制某个类所能产生对象。阻止建立某个类的对象，最容易的方法就是把该类的构造函数声明在类的private区域。禁止堆对象，禁止用于调用new，利用new操作符总是调用operator new函数这点来达到目的。

vector\<bool\> 返回代理类

选择容器类型。连续内存容器：把它的元素存放在一块或多块（动态分配）内存中。基于节点的容器：每一个（动态分配）的内存块中只存放一个元素。当发生元素的插入和删除操作时候，容器中原来的元素是否移动。注意迭代器删除的安全性。

不要试图编写独立于容器类型的代码。取所有容器功能的交集，舍各个容器独有的操作。

确保容器中的对象拷贝正确而高效。emplace/emplace_back，使容器包含指针而不是对象。

使用符合要求最小功能集的接口，函数耗费时间有时更优。调用 empty 而不是检查 size() 是否为0。

多元素操作，区间成员函数优先于与之对应的单元素成员函数。

不要创建包含 unique_ptr 的容器对象。

erase remove 使用 注意迭代器失效。优先使用容器提供的函数而不是stl通用函数。

allocator 的约定和限制。要提供嵌套的 rebind 模板，因为标准容器依赖该模板。不让你的分配子拥有随对象而不同的状态。

STL 容器一般不具有线程安全性。

vector和string优先于动态分配的数组，减轻工作负担。

使用 reserve 来避免不必要的重新分配。

注意 string 实现的多样性。引用计数，短字符优化。

C++ 标准要求 vector 中的元素存储在连续的内存中。string 中的数据不一定存储在连续的内存中，而且 string 的内部表示不一定是以空字符结尾的，（用c_str）。

使用swap除去多余的容量。

避免使用 vector < bool> 类型。vector\<bool\> 返回代理类。

相等(equality)的概念是基于 operator== 的。等价(equivalence)关系是以”在已排序的区间中对象值的相对顺序”为基础的，(less && not less)。标准关联容器是基于等价而不是相等。相等（==）。

包含指针的关联容器指定比较类型。

总是让比较函数在等值情况下返回 false。在 STL 中，对于 sort 函数中的排序算法，需要遵循严格弱序(strict weak ordering)的原则。x > y 等同于 y < x，x == y 等同于 !(x < y) && !(x > y)。

不要直接修改 set，map 等关联容器中的键。

只是频繁查找，考虑用排序的vector替代关联容器。

在map里，添加操作时，insert 效率比 operator[] 更高。更新操作时，operator[] 效率比 insert 更高。

iterator 优先于 const_iterator、reverse_iterator 以及 const_reverse_iterator，使容器的使用更为简单而有效。

使用 distance 和 advance 将容器的 const_iterator 转换成 iterator。

reverse_iterator 的 base() 函数产生对应的iterator。对于删除操作需要在ri.base()前面的位置。

对于逐个字符的输入请考虑使用 istreambuf_iterator 代替 std::istream_iterator。

像 transform 这样的算法把结果以新元素的形式插入，要确保目标容器区间足够大。

std::nth_element：用于排序一个区间，它使得位置n上的元素正好是全排序情况下的第n个元素。partial_sort：部分排序 topN，对指定区间段内是顺序的。std::partition：可以把所有满足某个特定条件的元素放在区间的前部。

需要删除元素，则需要在 remove 这一类算法之后调用 erase。remove 移动区间中的元素，不是真正意义上的删除。

注意有些算法要求使用排序的区间作为参数。binaray_search、lower_bound、upper_bound、equal_range、set_union、set_intersection、set_difference、set_symmetric_difference、merge、inplace_merge、includes。

通过 mismatch 或 lexicographical_compare 实现简单的忽略大小写的字符串比较。

使用accumulate或者for_each进行区间统计。

std::ptr_fun：将函数指针转换为函数对象。std::mem_fun：将成员函数转换为函数对象(指针版本)。std::mem_fun_ref：将成员函数转换为函数对象(引用版本)。

确保less与operator<具有相同的语义。

调用STL算法优先于手写的循环。但是如果你的循环很简单，而若使用STL算法来实现复杂的话，使用手写的循环更好。

容器的成员函数优先于同名的算法。成员函数往往速度快。

合理使用count、find、binary_search、lower_bound、upper_bound和equal_range。

考虑使用函数对象和lambda而不是函数作为STL算法的参数。如果试图将一个函数作为参数进行传递，编译器会隐式地将它转换成一个指向该函数的指针，并将该指针传递过去。函数指针参数抑制了内联机制。

避免产生”直写型”(write-only)的代码。它看似非常直接和简捷。代码被阅读的次数远远大于被编写的次数。软件的维护过程通常比开发过程需要消耗更多的时间。以人的角度写出自文档化的代码。  

包含标准和正确的头文件。当代码移植到其它平台上的时候，移植的压力会减轻。

在模版类型推到的时候，类型的引用部分被忽略。参数的const和volatile类型会被忽略。参数是数组或是函数名会退化为指针，除非这些参数是用来初始化引用的。

auto类型推导通常和模版类型推导是一致的，但是auto类型推导对于{}会推导为std::initializer_list，但是模版类型无法对其进行推导。

decltype 推导左值表达式会推导出 T&。

构造函数做函数重载的时候，{}会优先匹配带有std::initializer_list参数的版本。

使用nullptr替换NULL。利于编译查错，以及模板类型推导。

enum class 有作用域，不能进行隐式的类型转换，可以进行前向声明。

= default 使用编译器默认生成函数。= delete 删除函数。

要重写的函数添加override关键字，让编译器负责检查。

用noexcept声明的函数相比于没有使用noexcept声明的函数代码更具可优化性。

使用constexpr 编译期常量修饰。

让const成员函数是线程安全。

使用std::atomic变量可能会提供比mutex更好的性能。

编译器默认会生成的特殊成员函数会有默认构造函数、析构函数、拷贝操作、移动操作。当类没有显式的声明移动操作、拷贝操作和析构函数的时候，编译器才会生成默认的移动构造函数。

使用std::shared_ptr提供了方便的方法进行垃圾回收可以对任意共享资源的生命周期进行管理。 相比std::unique_ptr要大两倍，std::shared_pt要分配一个控制块，该控制块中包含了一个原子类型的引用计数、删除器、弱引用计数等。std::shared_ptr支持自定义删除器。使用make_shared初始化。

std::make_shared， std::make_unique 不适合使用自定义删除器以及通过{}进行初始值的设定。

用弱引用 std::weak_ptr可以探查std::shared_ptr指向的指针是否是悬挂指针，lock()。

Pimpl(Pointer to implementation) 是一种减少代码依赖和编译时间的C++编程技巧，其基本思想是将一个外部可见类(visible class)的实现细节（一般是所有私有的非虚成员）放在一个单独的实现类(implementation class)中。

std::move的实现其实是一个无条件将类型转换为右值类型，std::forward就是根据参数的类型有条件的进行cast转换，如果输入的参数是一个右值就转换为右值，否则就转换为左值。应用std::move到右值引用，std::forward到通用引用。若希望通过编译器进行返回值优化，则不要将std::move或std::forward应用到局部对象。

如果类型的声明不是type&&，或者没有发生类型推导，那么type&&表示的是一个右值引用。一个模版函数的参数类型是T&&，并且T的类型是推导出来的，或者一个对象使用auto&&这样的声明，那么这个函数的参数和要声明的对象都是通用引用类型。通用引用初始化的时候传入的是一个右值，那么就和右值引用一样，如果传入的是左值那么就和左值引用一样。

对通用引用进行重载的时候会导致问题，因为重载函数的类型匹配规则，导致了在类型参数不是完全一致的情况下都会去调用通用引用版本的函数。tag dispatch，std::enable_if。

T推导出带引用类型时，多个 && 产生引用折叠。

了解移动 move语义是否高效。例如std::array, SSO实现的std::string。

完美转发失败的例子总共有三类，第一类就是模版无法进行有效的类型推导，如上函数重载，模版重载，统一初始化。第二类则是模版推导的类型是错误的，如中0或者NULL 作为空指针，第三类则是引用无法指向传递过来的参数，如位域和静态const数据成员。

注意lambda捕获，捕获的this和引用捕获的生命周期，避免默认捕获。

移动捕获使用Init capture。

lambda 函数入参auto/auto&/auto&&。

优先使用lambda代替std::bind。可读性好。std::bind绑定重载函数必须显示的通告函数指针来指明。lambda是直接调用目标函数，编译器可以根据目标函数有选择的内联，但是std::bind本质上是通过函数指针指向目标函数不可以被内联。

优先使用基于任务的方法来替换替换基于线程。std::async 让标准库去管理线程。

注意对std::thread未detached调用join。

通过std::packaged_task创建的std::future，其析构不会隐式的进行join。

利用std::promise作一次性通信。

利用std::atomic内存序进行线程同步。atomic保证上下文执行顺序 ，volatile 变量状态实时同步。  

可复制的形参，在移动成本低并且一定会被复制的前提下，可以将其按值传递。  

用emplace接口代替insert，插入的值是通过构造函数插入到容器中，不是通过赋值。使用emplace系列函数的时候要注意确保传递正确的参数。  

对于运算符重载，二目运算符自由函数左侧参数可以隐式转换，而类成员函数不行。  

# **C++模板**
模板参数如果是按值传递的，那么相应的模板类型会 decay

推断指引（Deduction Guides）
修正已有的模板参数推断规则。
Stack( char const*) -> Stack<std::string>;		// since C++17


非类型模板参数是有限制的。通常它们只能是整形常量（包含枚举），指向
objects/functions/members 的指针，objects 或者 functions 的左值引用，或者是 std::nullptr_t
（类型是 nullptr）。  
浮点型数值或者 class 类型的对象都不能作为非类型模板参数使用  
```
template<auto Val, typename T = decltype(Val)>
T foo();					// since C++17
```

<br />

折叠表达式
```
// define class that combines operator() for variadic base classes:
template<typename… Bases>
struct Overloader : Bases…
{
using Bases::operator()…; // OK since C++17, use base class function define
};
```

零初始化，可对内置类型初始化
```
template<typename T>
void foo()
{
T x{}; // x is zero (or false) if T is a built-in type
}
```

模板类内定义模板成员  
```
template<typename T>
template<typename T2>
…
```

某些情况下， 在调用成员模板的时候需要显式地指定其模板参数的类型。  
```
std::cout << bs.template to_string<char, std::char_traits<char>, std::allocator<char>>();
// use .template call member template function
```  
  
<br />

 C++14 中引入的泛型 lambdas  
```
[] (auto x, auto y) {
return x + y;
}
```

<br />

C++14 变量模板
```
template<typename T>
constexpr T pi{3.1415926535897932385};
std::cout << pi<double> << ’\n’;
std::cout << pi<float> << ’\n’;
```

<br />

模板参数模板
```
template<typename T, template<typename Elem> class Cont>
class Stack {
Cont<T> elems; // elements
};
Stack<int, std::vector> vStack;

template<typename T>
std::enable_if_t<(sizeof(T) > 4), T>
foo() {
return T();
}

```

<br />

std::is_convertiable<FROM, TO>
```
std::is_constructible<>

class C
{
public:
…
// user-define the predefined copy constructor as deleted
// (with conversion to volatile to enable better matches)
C(C const volatile&) = delete;
// implement copy constructor template with better match:
template<typename T>
C (T const&) {
std::cout << "tmpl copy constructor\n";
}
…
};
std::enable_if_t<!std::is_integral<T>::value>
```

<br />

用concept对模板参数作限制，代替std::enable_if_t  
SFINAE substitution failure is not an error  

```
if constexpr true  // since C++17
```

继承自std::true_type/std::false_type，达成tag distributing实现控制  

std::invoke处理所有functional  
使用 decltype(auto)来完美转发返回值  
std::addressof返回对象地址（&可能符号重载）  
使用模板创造静态多态  

std::decay<T> 不需知道构造参数  

tuple 异质容器  
EBCO 空基类优化空间占用  

类型擦除 Type Erasure  

CRTP  
通过 基类虚函数+子类参数实例化其虚函数，使用时利用基类虚+创建模版实例化子类，实现调用。  
参考std::any,std::shared_ptr,std::function的实现  

<br />

Mixins
```
template<typename... Mixins>
class D : public Mixins...
{};
```
  
<br />
  
表达式模板  

元编程解决方案应该在如下 3 个维度中间做选择  

计算维度（Compution）  
反射维度（Reflection）  
生成维度（Generation）   
  
