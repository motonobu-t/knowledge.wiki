# ZeroMemory


```
#include<vector>
#include<iostream>
#include<Windows.h>
using std::vector;
using std::cout;
using std::endl;

struct Data1 {
	vector<int32_t> values;

	Data1(size_t size) {
		ZeroMemory(this, sizeof(Data1));
		values.reserve(size);
	}

};


int main(int32_t,char**) {
	Data1 d{5};

	for (int8_t i = 0; i < 5; i++) {
		d.values.push_back(10 * i);
		cout << d.values.back() << endl;
	}


}
```


Zeromemoryをよく知らない人からすれば一見問題なさそうな感じですが、
問題しかありません。
このソースを実行するとコンストラクタの「values.reserve(size);」でエラーが発生します。

Zeromemoryマクロを使ってクラスの中身全てを0クリアしているのが問題で、
vector内部で使われている変数まで0にしてしまいます。
vector内部でのみ使われているアクセス用のポインタのアドレスまで0にされているため、
正しくアクセスできず、エラーが発生します。

```
#include<vector>
#include<iostream>
#include<Windows.h>
using std::vector;
using std::cout;
using std::endl;


struct Data2 {
	vector<int32_t> *values;
	Data2(size_t size) {
		ZeroMemory(this, sizeof(Data2));
		values = new vector<int32_t>;
	}
};



int main(int32_t,char**) {
	Data2 d{5};

	for (int8_t i = 0; i < 5; i++) {
		d.values->push_back(10 * i);
		cout << d.values->back() << endl;
	}


}
```