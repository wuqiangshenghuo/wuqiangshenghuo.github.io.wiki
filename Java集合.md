# Collection
## Set
### HashSet 
1. HashSet内部维护一个HashMap: private transient HashMap<E,Object> map,add元素时将值作为key存入到HashMap中,因此,HashSet是无序的不可重复集
### LinkedHashSet
1. LinkedHashSet继承HashSet,不过内部维护HashMap为LinkedHashMap。因此,LinkedHashSet是有序的不可重复集。
### TreeSet
## List
### ArrayList
1. 描述：ArrayList就是基于数组的一个线性表,内部维护一个Object数组： private transient  Object[]elementData, 初始容量默认为10,也可以通过构造方法设置初始容量值,扩容时int newCapacity = (oldCapacity * 3)/2 + 1,任何操作都基于elementData数组。
1. 常用API: 添加元素支持指定下标和末尾添加add(int,E),add(E), 访问元素get(int), 替换元素set(int,E), 删除指定下标元素remove(int),删除值为指定值第一个下标元素remove(Object),范围删除removeRange(int fromIndex, int toIndex), 清空clear(),转数组 toArray(),是否包含contains(Object),下标函数indexOf(Object),lastIndexOf(Object),是否为空isEmpty()。
1. 特点：
* 1.随机访问速度极快
* 2.不适合频繁进行插入和删除操作，因为每次插入和删除都需要移动数组中的元素
* 3.非线程安全      
  
### Vector
1. Verctor是ArrayList的线程安全版,和ArrayList基本一致,大部分方法使用同步关键字synchronized修饰。
### LinkedList
1. LinkedList内部维护一个Entry实例的双向循环链表:private transient Entry<E> header = new Entry<E>(null, null, null),每个Entry实例包含前后元素的引用:Entry<E> next,Entry<E> previous.
1. 具体API查看JDK源码
1. 特点：
* 1.随机访问速度较慢。查找一个元素需要heander元素开始一个一个遍历
* 2.适合于在链表中间需要频繁进行插入和删除操作
* 3.非线程安全


## Queue
### PriorityQueue
#  Map
###  HashMap
1. HashMap是数组和链表的结合体,内部维护transient Entry[] table数组,每个数组元素作为链表的头部元素。Entry实例持有链表中下一元素的引用.数组默认容量为16,默认加载因子0.75,当容量超过临界值时将发生扩容 resize(2 * table.length)。
1. set(key,value):先将key的hash值与table.length按位与运算得出key将存放的下标位置,然后遍历该下标位置的链表,通过equals方法比较key,若存在则覆盖value值,若不存在则将新键值对放入链表头部。get(key)方法同理
1. key,value可为空
### LinkedHashMap
1. LinkedHashMap继承了HashMap,除了拥有HashMap的结构外内部外维护一个双向链表private transient Entry<K,V> header,用来记录访问顺序或插入顺序。内部类Entry增加before,after属性,当accessOrder为true时,插入或访问元素时将该元素放在header元素前面
### HashTable
1. HashTable和HashMap数据结构基本一致,区别于HashTable大多数方法使用同步关键字synchronized修饰。
### TreeMap