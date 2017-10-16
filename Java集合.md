# Collection
## Set
### HashSet 
### LinkedHashSet
### TreeSet
## List
### ArrayList
1. 描述：ArrayList就是基于数组的一个线性表,内部维护一个Object数组： private transient  Object[]elementData, 初始容量默认为10,也可以通过构造方法设置初始容量值,扩容时int newCapacity = (oldCapacity * 3)/2 + 1,任何操作都基于elementData数组。
1. 常用API: 添加元素支持指定下标和末尾添加add(int,E),add(E), 访问元素get(int), 替换元素set(int,E), 删除指定下标元素remove(int),删除值为指定值第一个下标元素remove(Object),范围删除removeRange(int fromIndex, int toIndex), 清空clear(),转数组 toArray(),是否包含contains(Object),下标函数indexOf(Object),lastIndexOf(Object),是否为空isEmpty()。
1. 优点：随机访问速度极快。
   缺点：不适合频繁进行插入和删除操作，因为每次插入和删除都需要移动数组中的元素。      
  
### Vector
1. Verctor是ArrayList的线程安全版,和ArrayList基本一致,大部分方法使用同步关键字synchronized修饰。
### LinkedList
1. LinkedList内部维护一个Entry实例的双向列表,每个Entry实例包含前后元素的引用,内部类Entry源码为：
private static class Entry<E> {
	E element;
	Entry<E> next;
	Entry<E> previous;

	Entry(E element, Entry<E> next, Entry<E> previous) {
	    this.element = element;
	    this.next = next;
	    this.previous = previous;
	}
}
## Queue
### PriorityQueue
#  Map
###  HashMap
### LinkedHashMap
### HashTable
### TreeMap