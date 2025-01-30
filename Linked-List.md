# Linked List
### 203. 移除链表元素
一个循环内若删除元素则不要跳到下一个节点。

### 707. 设计链表
记！
```cpp
class MyLinkedList {
public:
    // 定义链表节点结构体
    struct LinkedNode {
        int val;
        LinkedNode* next;
        LinkedNode(int val):val(val), next(nullptr){}
    };

    // 初始化链表
    MyLinkedList() {
        _dummyHead = new LinkedNode(0); // 这里定义的头结点 是一个虚拟头结点，而不是真正的链表头结点
        _size = 0;
    }

    // 获取到第index个节点数值，如果index是非法数值直接返回-1， 注意index是从0开始的，第0个节点就是头结点
    int get(int index) {
        if (index > (_size - 1) || index < 0) {
            return -1;
        }
        LinkedNode* cur = _dummyHead->next;
        while(index--){ // 如果--index 就会陷入死循环
            cur = cur->next;
        }
        return cur->val;
    }

    // 在链表最前面插入一个节点，插入完成后，新插入的节点为链表的新的头结点
    void addAtHead(int val) {
        LinkedNode* newNode = new LinkedNode(val);
        newNode->next = _dummyHead->next;
        _dummyHead->next = newNode;
        _size++;
    }

    // 在链表最后面添加一个节点
    void addAtTail(int val) {
        LinkedNode* newNode = new LinkedNode(val);
        LinkedNode* cur = _dummyHead;
        while(cur->next != nullptr){
            cur = cur->next;
        }
        cur->next = newNode;
        _size++;
    }

    // 在第index个节点之前插入一个新节点，例如index为0，那么新插入的节点为链表的新头节点。
    // 如果index 等于链表的长度，则说明是新插入的节点为链表的尾结点
    // 如果index大于链表的长度，则返回空
    // 如果index小于0，则在头部插入节点
    void addAtIndex(int index, int val) {

        if(index > _size) return;
        if(index < 0) index = 0;        
        LinkedNode* newNode = new LinkedNode(val);
        LinkedNode* cur = _dummyHead;
        while(index--) {
            cur = cur->next;
        }
        newNode->next = cur->next;
        cur->next = newNode;
        _size++;
    }

    // 删除第index个节点，如果index 大于等于链表的长度，直接return，注意index是从0开始的
    void deleteAtIndex(int index) {
        if (index >= _size || index < 0) {
            return;
        }
        LinkedNode* cur = _dummyHead;
        while(index--) {
            cur = cur ->next;
        }
        LinkedNode* tmp = cur->next;
        cur->next = cur->next->next;
        delete tmp;
        //delete命令指示释放了tmp指针原本所指的那部分内存，
        //被delete后的指针tmp的值（地址）并非就是NULL，而是随机值。也就是被delete后，
        //如果不再加上一句tmp=nullptr,tmp会成为乱指的野指针
        //如果之后的程序不小心使用了tmp，会指向难以预想的内存空间
        tmp=nullptr;
        _size--;
    }

    // 打印链表
    void printLinkedList() {
        LinkedNode* cur = _dummyHead;
        while (cur->next != nullptr) {
            cout << cur->next->val << " ";
            cur = cur->next;
        }
        cout << endl;
    }
private:
    int _size;
    LinkedNode* _dummyHead;

};
```
### 206. 反转链表
```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        if (head==nullptr||head->next==nullptr) return head;
        ListNode* cur = head;
        ListNode* tmp = cur->next;
        ListNode* tmp1 = tmp->next;
        cur->next = nullptr;
        
        while (tmp1!=nullptr) {
            tmp->next = cur;
            cur = tmp;
            tmp = tmp1;
            tmp1 = tmp1->next;
            cout<<cur->val<<endl;
        }
        tmp->next = cur;
        head = tmp;
        return head;
    }
};
```
循环结束后不要忘记将最后两个节点链接。

### 19. 删除链表倒数第N个节点
删除链表节点通常最好使用dummyHead，因为要避免head被删除。
用fast和slow来确定倒数第N个节点的位置(slow->next是要被删除的元素)，删除slow->next比删除slow本身更好操作，若原head被删除，则新的head为dummyHead->next。
```cpp
class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int n) {
        if (head==nullptr) return head;
        ListNode* dummyHead = new ListNode(0);
        ListNode* fast = dummyHead;
        ListNode* slow = dummyHead;
        
        dummyHead->next = head;

        for (int i=0; i<=n; i++) {
            fast = fast->next;
        }

        while (fast!=nullptr) {
            fast = fast->next;
            slow = slow->next;
        }

        ListNode* tmp = slow->next;
        slow->next = slow->next->next;
        delete tmp;
        head = dummyHead->next;
        return head;
    }
};
```

### 160. 相交链表
注意这两种的区别，第二种若相交点为链表末尾则无法检测。
```cpp
while (curA!=NULL) {
	if (curA==curB) {
		return curA;
	}
    curA = curA->next;
    curB = curB->next;
}

while (curA->next!=NULL) {
    curA = curA->next;
    curB = curB->next;
	if (curA==curB) {
		return curA;
	}
}
```

### 142. 环形链表
![explain](https://github.com/zhangyufan123/LeedCode/blob/master/8d424dc702d2b3de1b09218f9e469b7.jpg)