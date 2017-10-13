# Collection
## Set
### HashSet 
### LinkedHashSet
### TreeSet
## List
### ArrayList
1.内部维护一个Object数组： private transient  Object[]elementData,
初始容量默认为10,也可以通过构造方法设置初始容量值,扩容时int newCapacity = (oldCapacity * 3)/2 + 1;
2. 添加元素支持指定下标和末尾添加add(int,E),add(E),
访问元素get(E),
替换元素set(int,E),
删除指定下标元素remove(int),删除值为指定值第一个下标元素remove(Object),范围删除removeRange(int fromIndex, int toIndex)
清空clear()
3.转数组 toArray(),源码为 return Arrays.copyOf(elementData, size);
       
  
### Vector
### LinkedList
## Queue
### PriorityQueue
#  Map
###  HashMap
### LinkedHashMap
### HashTable
### TreeMap