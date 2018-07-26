Welcome to the STL wiki!

// STL.cpp : Defines the entry point for the console application.
//

#include "stdafx.h"
#include <iostream>

using namespace std;


/*template<class T>
T rezult(T x)
{
	return x / 2;
}

int main()
{
	int x = 5;
	std::cout << x / 2 << std::endl;

	double y = 5.0;
	std::cout << y / 2 << std::endl;

	std::cout << rezult(5) << std::endl << rezult(5.0) << std::endl;

=================================================================

}

class PairDouble
{
public:
	PairDouble(double x1, double y1): x(x1), y(y1) {}
	void showQ();
private:
	double x, y;
};

void PairDouble::showQ()
{
	std::cout << x / y << std::endl;
}

template <class T>
class Pair
{
public:
	Pair(T x1, T y1) : x(x1), y(y1) {}
	void showQ();
private:
	T x, y;
};

template<class T>
void Pair<T>::showQ()
{
	std::cout << x / y << std::endl;
}

int main()
{
	PairDouble z(25.0, 2.0);
	z.showQ();
	
	Pair<double> a(37.0, 5.0);
	Pair<int> u(37, 5);
	a.showQ();
	u.showQ();
	return 0;
}

==============================================



namespace A
{
	int i = 10;
}

namespace B
{
	int i = 20;
}

void fA()
{
	using namespace A;
	std::cout << "In fA: \t" << 
	A::i << " " << B::i << " " << i << std::endl;
}

void fB()
{
	using namespace B;
	std::cout << "In fB: \t" <<
	A::i << " " << B::i << " " << i << std::endl;
}

int main()
{
	fA(); fB();
	std::cout << "In main:" <<
	A::i << " " << B::i << std::endl;
	// std::cout << i << std::endl; Здесь это не доступно
	using A::i;
	std::cout << i << std::endl; // А это работает
	return 0;
}

=======================================================



#define bool int
#define true 1
#define false 0

int main()
{
	bool b;
	return 0;

}

=========================================================



#include<vector>

int main()
{
	vector<int> v;
	int x;
	cout << "Enter posiitve integers, followed by 0:\n";
	while (cin >> x, x != 0)
		v.push_back(x);
	vector<int>::iterator i;
	for (i = v.begin(); i != v.end(); ++i)
		cout << *i << " ";
	cout << endl;

	i = v.end();
	if (i != v.begin())
	{
		do
			cout << *--i << " ";
		while (i != v.begin());
	}
	
	cout << endl;
	
	return 0;
	
}

=========================================================


#include<list>

void showlist(const char *str, const list<int> &L)
{
	list<int>::const_iterator i;
	cout << str << endl << " ";
	for (i = L.begin(); i != L.end(); ++i)
		cout << *i << " ";
	cout << endl;
}

int main()
{
	list<int> L;
	int x;
	cout << "Enter positive integers, followed by 0:\n";
	while (cin >> x, x != 0)
		
	L.push_back(x);
	showlist("Initial list: ", L);
	
	L.push_front(123);
	showlist("After inserting 123 at the beginning: ", L);
	
	list<int>::iterator i = L.begin();
	L.insert(++i, 456);
	showlist("After inserting 456 at the second positioon: ", L);
	
	i = L.end();
	L.insert(--i, 999);
	showlist("After inserting 999 just before the end: ", L);
	
	i = L.begin(); 
	x = *i;
	L.pop_front();
	cout << "Deleted at the beginning: " << x << endl;
	showlist("After this deletion: ", L);
	
	i = L.end();
	x = *--i;
	L.pop_back();
	cout << "Dleted at the end: " << x << endl;
	showlist("After this deletion: ", L);
	
	i = L.begin();
	x = *++i;
	cout << "To be deleted: " << x << endl;
	
	L.erase(i);
	showlist("After this deletioon (of second element): ", L);
	
	
	return 0;
}

===================================================



#include<vector>
#include<algorithm>

int main()
{
	vector<int> v;
	int x;
	cout << "Enter posiitve integers, followed by 0:\n";
	while (cin >> x, x != 0)
		v.push_back(x);
	sort(v.begin(), v.end());
	cout << "After sorting: \n";
	vector<int>::iterator i;
	for (i = v.begin(); i != v.end(); ++i)
		cout << *i << " ";
	cout << endl;
	return 0;
}


============================================================
1.5


#include<vector>
#include<algorithm>
using namespace std;

int main()
{
	vector<int> v;
	int x;
	cout << "Enter posiitve integers, followed by 0:\n";
	while (cin >> x, x != 0)
		v.push_back(x);
	cout << "Value to be searched for: ";
	cin >> x;
	vector<int>::iterator i = find(v.begin, v.end, x);
	if (i == v.end())
		cout << "Not found\n";
	else
	{
		cout << "Found";
		if (i == v.begin())
			cout << " as the first element";
		else
			cout << " after " << *--i;
	}
	cout << endl;

	return 0;
}

=========================================================
1.6


#include<vector>
#include<list>
#include<algorithm>
using namespace std;

int main()
{
	int a[4] = { 10, 20, 30, 40 };
	vector<int> v(a, a + 4);
	list<int> L(4);   // список из 4 элементов
	copy(v.begin(), v.end(), L.begin());
	list<int>::iterator i;
	for (i = L.begin(); i != L.end(); ++i)
		cout << *i << " "; // Результат 10 20 30 40
	cout << endl;

	return 0;
}


=========================================================
1.7


#include<vector>
#include<list>
#include<algorithm>
#include<iterator>
using namespace std;

int main()
{
	int a[4] = { 10, 20, 30, 40 };
	vector<int> v(a, a + 4);
	list<int> L(5, 123);   // список из 5 элементов
	list<int>::iterator i = L.begin();
	++i;
	++i;
	copy(v.begin(), v.end(), inserter(L, i));
	for (i = L.begin(); i != L.end(); ++i)
		cout << *i << " "; // Результат 10 20 30 40
	cout << endl;

	return 0;
}


=========================================================
1.7


#include<vector>
#include<list>
#include<algorithm>
#include<iterator>
using namespace std;

int main()
{
	vector<int> a(5);
	a[0] = 2; a[1] = 3; a[2] = 8;
	a[3] = 20; a[4] = 25;
	int b[6] = { 7, 9, 23, 28, 30, 33 };
	list<int> c;   // список с начало пуст
	merge(a.begin(), a.end(), b, b + 6, inserter(c, c.begin()));
	list<int>::iterator i;
	for (i = c.begin(); i != c.end(); ++i)
		cout << *i << " "; // 
	cout << endl;

	return 0;
}

===================================================
1.8



#include<vector>
#include<string>
#include<algorithm>
#include<iterator>
using namespace std;

struct entry
{
	long nr;
	char name[30];
	bool operator < (const entry &b) const
	{
		return strcmp(name, b.name) < 0;
//		return nr < b.nr;
	}
};

int main()
{
	entry a[3] = { {10, "Betty"}, {11, "James"}, {80, "Jim"} },
		b[2] = { {16, "Fred"}, {20, "William"} },
		c[5], *p;
	merge(a, a + 3, b, b + 2, c);
	for (p = c; p != c + 5; p++)
		cout << p->nr << " " << p->name << endl;
	cout << endl;
	
	return 0;
}

==================================================

// Используем алгоритм copy для ввода-вывода

#include <fstream>
#include<iterator>
#include<vector>

using namespace std;

#if defined(_BORLANDC_) && _BORLANDC_ == 0x530
							//Для BC5.3:
tytedef istream_iterator<int,
	char,
	char_traits<char>,
	ptrdiff_t>
	istream_iter;
#elif defined(_BORLANDC_) // Для BC5.2:

typedef istream_iterator<int, ptrdiff_t> istream_iter;
#else						// Для BC5.0:
typedef istream_iterator<int> istream_iter;
#endif

int main()
{
	vector<int> a;

	ifstream file("example.txt");
	if (file.fail())
	{
		cout << "Cannot open file example.txt.\n";
		return 1;
	}
	copy(istream_iter(file), istream_iter(),
		inserter(a, a.begin()));
	copy(a.begin(), a.end(),
#if defined(_BORLANDC_) && _BORLANDC_ == 0x530
		ostream_iterator<int,
		char, char_traits<char> >(cout, " "));
#else 
		ostream_iterator<int>(cout, " "));
#endif
	cout << endl;
	return 0;
}


==========================================


//1.10

#include<string>
#include<algorithm>

int main()
{
	char str[] = "abcabcabc";
	int n = strlen(str);
//	replace(str, str + n, "b", "q");
	reverse(str, str + strlen(str));
	cout << str << endl;

	return 0;
}

==========================================


//1.11

#include<algorithm>

//#include <fstream>
#include<iterator>

bool comparefun(int x, int y)
{
	return x > y;
}

int main()
{
	const int N = 8;
	int a[N] =
	{ 1234, 5432, 8943, 3346, 9831, 7842, 8863, 9820 };
	cout << "Before sorting:\n";
	copy(a, a+N, 
		ostream_iterator<int>(cout, " "));
	cout << endl;
	sort(a, a+N, comparefun);
	cout << "After sorting in descending order:\n";
	copy(a, a+N, ostream_iterator<int>(cout, " "));
	cout << endl;

	return 0;
}


=============================================
1.12



class compare
{
public:
	int operator()(int x, int y)const
	{
		return x > y;
	}
};

int main()
{
	compare v;
	cout << v(2, 15) << endl; // Вывод: 0
	cout << compare()(5, 3) << endl; // Вывод: 1
	cout << endl;
	
	return 0;
}

=================================================



#include<algorithm>
#include<iterator>

class compare
{
public:
	bool operator()(int x, int y)const
	{
		return x > y;
	}
};

int main()
{
	const int N = 8;
	int a[N] = 
	{ 1234, 5432, 8943, 3346, 9831, 7842, 8863, 9820 };
	cout << "Before sorting:\n";
	copy(a, a + N, ostream_iterator<int>(cout, " "));
	cout << endl;
	sort(a, a + N, compare());
	cout << "After sorting in descending order:\n";
	copy(a, a + N, ostream_iterator<int>(cout, " "));
	cout << endl;

	return 0;
}


=============================================


#include<algorithm>
#include<iterator>
#include<functional>

int main()
{
	const int N = 8;
	int a[N] =
	{ 1234, 5432, 8943, 3346, 9831, 7842, 8863, 9820 };
	cout << "Before sorting:\n";
	copy(a, a + N, ostream_iterator<int>(cout, " "));
	cout << endl;
	sort(a, a + N, greater<int>());
	cout << "After sorting in descending order:\n";
	copy(a, a + N, ostream_iterator<int>(cout, " "));
	cout << endl;

	return 0;
}

==================================================



// find_if.cpp: Демонстрация флгоритма find_if
#include<vector>
#include<algorithm>

bool condition(int x)
{
	return 3 <= x && x <= 8;
}

int main()
{
	vector<int> v;
	v.push_back(10);
	v.push_back(7);
	v.push_back(4);
	v.push_back(1);
	vector<int>::iterator i;
	i = find_if(v.begin(), v.end(), condition);
	if (i != v.end())
		cout << "Found element: " << *i << endl;

	return 0;
}

================================================


//remove.cpp: Алгоритм remove

#include<vector>
#include<algorithm>
#include<iterator>

void out(const char *s, const vector<int> &v)
{
	cout << s;
	copy(v.begin(), v.end(),
		ostream_iterator<int>(cout, " "));
	cout << endl;
}

int main()
{
	vector<int> v;
	vector<int>::iterator new_end;
	v.push_back(1);
	v.push_back(4);
	v.push_back(1);
	v.push_back(3);
	v.push_back(1);
	v.push_back(2);
	out("Interal sequence v:\n", v);
	new_end = remove(v.begin(), v.end(), 1);
	out("After new_end = remove(v.begin(), " 
		"v.end(), 1):\n", v);
	v.erase(new_end, v.end());
	out("After v.erase(new_end, v.end()):\n", v);

	return 0;
}


================================================


//remove_if.cpp: Алгоритм remov_if

#include<vector>
#include<algorithm>
#include<iterator>

void out(const char *s, const vector<int> &v)
{
	cout << s;
	copy(v.begin(), v.end(),
		ostream_iterator<int>(cout, " "));
	cout << endl;
}

bool cond(int x)
{
	return x <= 2;
}

int main()
{
	vector<int> v;
	vector<int>::iterator new_end;
	v.push_back(1);
	v.push_back(4);
	v.push_back(1);
	v.push_back(3);
	v.push_back(1);
	v.push_back(2);
	out("Interal sequence v:\n", v);
	new_end = remove_if(v.begin(), v.end(), cond);
	v.erase(new_end, v.end());
	out("After arasing all alaments <= 2:\n", v);

	return 0;
}



//auto_ptr.cpp: Данные соответствует
// только один указатель 
#include<iostream>
#include<memory>

int main()
{
	auto_ptr<int> a(new int), b;
	*a.get() = 123;
	cout << "*a.get() = " << *a.get() << endl;
	b = a;
	cout << "The assignment b = a has been executer.\n";
	if (a.get() == NULL)
		cout << "As a result, a.get() is NULL \n";
	cout << "*b.get() = " << *b.get() << endl;
	
	return 0;
}


==========================================


//accum1.cpp: Вычисление сумм.

//#include<iostream>
#include<numeric>
//using namespace std;

int main()
{
	const int N = 8;
	int a[N] = { 4, 12, 3, 6, 10, 7, 8, 5 }, sum = 0;
	sum = accumulate(a, a + N, sum);
	cout << "Sum of all alaments: " << sum << endl;
	cout << "1000 + a[2] + a[3] + a[4] = "
		<< accumulate(a + 2, a + 5, 1000) << endl;
	return 0;
}


===============================



//accm2.cpp: Вычисление произведения.

#include<numeric>
#include<algorithm>
#include<functional>

int main()
{
	const int N = 4;
	int a[N] = { 2, 10, 5, 3 }, prod = 1;
	prod = accumulate(a, a + N, prod, multiplies<int>());
	// ("miliplies" бывший "times")
	cout << "Priduct of all elements: " << prod << endl;
	
	return 0;
}



============================== =



//accm3.cpp: Вычисление произведения.
//			1 * a[0] + 2 * a[1] + 4 * a[2] + 8 * a[3].

#include<numeric>

class fun
{
public:
	fun() { i = 1; }
	int operator()(int x, int y)
	{
		int u = x + i * y;
		i *= 2;
		return u;
	}
private:
	int i;
};

int main()
{
	const int N = 4;
	int a[N] = { 7, 6, 9, 2 }, prod = 0;
	prod = accumulate(a, a + N, prod, fun());
	cout << prod << endl;

	return 0;
}


============================== =



//for_each.cpp: Алгоритм for_each.

#include<algorithm>

void display(int x)
{
	static int i = 0;
	cout << "a[" << i++ << "] = " << x << endl;
}

int main()
{
	const int N = 4;
	int a[N] =
	{ 1234, 5432, 8943, 3346 };
	for_each(a, a + N, display);

	return 0;
}


==========================================================


//cout_e.cpp: Подсчет количества букв "е".
#include<string>
#include<algorithm>

int main() //Для ВС 5.2 требуются изменения (см.ниже)
{
	const char *p =
		"This demonstrates the Standard Template Library";
	int n = count(p, p + strlen(p), 'e');
	cout << n << " occurrences of 'e' found.\n";

	return 0;
}


==================================================================


//countvw1.cpp: Сосчитать, сколько раз гласные
//				a, e, i, o, u встречаются в заданной строке
//				первая версия

#include<string>
#include<algorithm>

int main() //Для ВС 5.2 требуются изменения (см.ниже)
{
	const char *p =
		"This demonstrates the Standard Template Library",
	*q = p + strlen(p);

	int n = count(p, q, 'a') +
		count(p, q, 'e') +
		count(p, q, 'i') +
		count(p, q, 'o') +
		count(p, q, 'u');
	cout << n << " vowels (a, e, i, o, u) found.\n";
	// n = 13

	return 0;
}

=============================================================


//countvw1.cpp: Сосчитать, сколько раз гласные
//				a, e, i, o, u встречаются в заданной строке
//				вторая версия

#include<string>
#include<algorithm>

bool found(char ch)
{
	return ch == 'a' || ch == 'e' || ch == 'i' ||
		ch == 'o' || ch == 'u';
}

int main()
{
	const char *p =
		"This demonstrates the Standard Template Library";
		int n = count_if(p, p + strlen(p), found);
		cout << n << " vowels (a, e, i, o, u) found.\n";
	// n = 13

	return 0;
}
===============================================================
//set.cpp: Два индентичных множества, 
//			созданных разными способами

#include<set>

int main()
{
	set<int, less<int> > S, T;
	S.insert(10);
	S.insert(20);
	S.insert(30);
	S.insert(10);
	T.insert(20);
	T.insert(30);
	T.insert(10);
	if (S == T)
		cout << "Equal sets, containing:\n";
	for (set<int, less<int>>::iterator i = T.begin(); i != T.end(); i++)
		cout << *i << " ";
	cout << endl;

	return 0;
}
===============================================================

//set.cpp: Два индентичных множества, 
//			созданных разными способами

#include<set>
#include<iterator>

int main()
{
	multiset<int, less<int> > S, T;
	S.insert(10);
	S.insert(20);
	S.insert(30);
	S.insert(10);
	T.insert(20);
	T.insert(30);
	T.insert(10);
	if (S == T)
		cout << "Equal multisets, containing:\n";
	else
		cout << "Unequal multisets:\n";

	cout << "S: ";
	copy(S.begin(), S.end(), ostream_iterator<int>(cout, " "));
	cout << endl;
	cout << "T: ";
	copy(T.begin(), T.end(), ostream_iterator<int>(cout, " "));
	cout << endl;

	return 0;
}


===============================================

// map1.cpp: Первая программа со словорями
#include <map>
#include <string>

class compare
{
public:
	bool operator()(const char *s, const char *t)const
	{
		return strcmp(s, t) < 0;
	}
};

int main()
{
	map<const char*, long, compare> D;

	D["Jonson, J."]		= 12345;
	D["Smith, P."]		= 54321;
	D["Shaw, A."]		= 99999;
	D["Atherton, K."]	= 11111;
	char GivenName[30];
	cout << "Enter a name: ";
	cin.get(GivenName, 30);
	if (D.find(GivenName) != D.end())
		cout << "The number is " << D[GivenName];
	else
		cout << "Not found.";
	cout << endl;

	return 0;
}
======================================================



// multimap.cpp: Множество с дубликатами,
//				содержащие одинаковые ключи

#include <map>
#include <set>
#include <string>

class compare
{
public:
	bool operator()(const char *s, const char *t)const
	{
		return strcmp(s, t) < 0;
	}
};

typedef multimap<char*, long, compare> mmtype ;


int main()
{
	mmtype D;
	D.insert(mmtype::value_type ( "Jonson, J.", 12345));
	D.insert(mmtype::value_type ("Smith, P.", 54321));
	D.insert(mmtype::value_type ( "Jonson, J.", 10000));
	
	cout << "Thare are " << D.size() << " elements.\n";

	return 0;
}


================================================================

// pairs.cpp: Операции с парами
#include<utility>

int main()
{
	pair<int, double> P(123, 4.5), Q = P;
	Q = make_pair(122, 4.5);
	cout << "P: " << P.first << " " << P.second << endl;
	cout << "Q: " << Q.first << " " << Q.second << endl;
	if (P > Q) cout << "P > Q\n";
	++Q.first;
	cout << "After ++Q.first: ";
	if (P == Q) cout << "P == Q\n";
	
	return 0;
}

======================================================

// map2: Второе приложние, использующая класс
//		пар (словарь): телефонный справочник.

#include<fstream>
#include<iomanip>
#include<stdlib.h>
#include<string>
#include<map>
const int maxlen = 200;

class compare 
{
public:
	bool operator()(const char *s, const char *t)const
	{
		return strcmp(s, t) < 0;
	}
};

typedef map<char*, long, compare> directype;

void ReadInput(directype &D)
{
	ifstream ifstr("phone.txt");
	long nr;
	char buf[maxlen], *p;
	if (ifstr)
	{
		cout << "Записи, считанные из файла phone.txt:\n";
		for (; ;)
		{
			ifstr >> nr;
			ifstr.get(); // пропустить пробел
			ifstr.getline(buf, maxlen);
			//ifstr.getline;
			if (!ifstr) break;
			cout << setw(9) << nr << " " << buf << endl;
			p = new char[strlen(buf) + 1];
			strcpy_s(p, strlen(buf) + 1, buf);	// new
//			strcpy(p, buf);						// old
			D[p] = nr;
		}
	}
	ifstr.close();
}

void ShowCommands()
{
	cout <<
		"Команды:	?имя		: найти номер телефона,\n"
		"			/имя		: удалить\n"
		"			!имя номера : вставить (или обновить)\n"
		"			*			: список телефонных книг\n"
		"			=			: сохранить в файле\n"
		"			#			: выход" << endl;
}					

void ProcessCommands(directype &D)
{
	ofstream ofstr;
	long nr;
	char ch, buf[maxlen], *p;
	directype::iterator i;
	for (; ;)
	{
		cin >> ch;	//Пропустить любой напечатаемый символ
					//и прочесть ch
		switch (ch)
		{
		case '?': case '/':			// найти или удалить
			cin.getline(buf, maxlen);
			i = D.find(buf);
			if (i == D.end()) cout << "Не найдено.\n";
			else					// Ключ найден
				if (ch == '?')		//Команда 'Найти'
					cout << "Номер: " << (*i).second << endl;
				else				//Команда 'Удалить'
				{
					delete[](*i).first; D.erase(i);
				}
			break;
		case '!':					//добавить (или обновить)
			cin >> nr;
			if (cin.fail())
			{
				cout << "Применение: числовое имя\n";
				cin.clear(); cin.getline(buf, maxlen);
				break;
			}
			cin.get();				//Пропусть пробел
			cin.getline(buf, maxlen);
			i = D.find(buf);
			if (i == D.end())
			{
				p = new char[strlen(buf) + 1];
				strcpy_s(p, strlen(buf) + 1, buf);	// new
//				strcpy(p, buf);						// old
				D[p] = nr;
			}
			else (*i).second = nr;
			break;
		case'*':
			for (i = D.begin(); i != D.end(); i++)
				cout << setw(9) << (*i).second << " "
				<< (*i).first << endl;
			break;
		case'=':
			ofstr.open("phone.txt");
			if (ofstr)
			{
				for (i = D.begin(); i != D.end(); i++)
					ofstr << setw(9) << (*i).second << " "
					<< (*i).first << endl;
				ofstr.close();
			}
			else cout << "Не удается открыть выходной файл.\n";
			break;
		case'#': break;
		default:
			cout << "использование: * (список), ? (найти), = (сохранить), "
				"/  (удалить), ! (вставить), или # (выйти).\n";
			cin.getline(buf, maxlen); 
			break;
		}
		if (ch == '#') break;
	}
}

int main()
{
	setlocale(LC_ALL, "rus");
	directype D;
	ReadInput(D);
	ShowCommands();
	ProcessCommands(D);
	for (directype::iterator i = D.begin(); i != D.end();
	++i) delete[](*i).first;
	
	return 0;

}
/*
=====================================================


// map2:(копия) Второе приложние, использующая класс
//		пар (словарь): телефонный справочник.

#include<fstream>
#include<iomanip>
#include<stdlib.h>
#include<string>
#include<map>
const int maxlen = 200;

class compare
{
public:
	bool operator()(const char *s, const char *t)const
	{
		return strcmp(s, t) < 0;
	}
};

typedef map<char*, long, compare> directype;

void ReadInput(directype &D)
{
	ifstream ifstr;
	ifstr.open(*phone.txt);
	long nr;
	char buf(maxlen), *p;
	if (ifstr)
	{
		cout << "Entries read from file phone.txt:\n";
		for (; ;)
		{
			ifstr >> nr;
			ifstr.get(); // пропустить пробел
			ifstr.getline(buf, 50);
			//ifstr.getline;
			if (!ifstr) break;
			cout << setw(9) << nr << " " << buf << endl;
			p = new char(strlen(buf) + 1);
			strcpy(p, buf);
			D[p] = nr;
		}
	}
	ifstr.close();
}

void ShowCommands()
{
	cout <<
		"Commands:	?name		: find phone number,\n"
		"			/name		:delete\n"
		"			!number name: insert (or update)\n"
		"			*			: list whol phonebook\n"
		"			=			: save in file\n"
		"			#			:exit" << endl;
}

void ProcessCommands(directype &D)
{
	ofstream ofstr;
	long nr;
	char ch, buf[maxlen], *p;
	directype::iterator i;
	for (; ;)
	{
		cin >> ch;	//Пропустить любой напечатаемый символ
					//и прочесть ch
		switch (ch)
		{
		case '?': case '/':			// найти или удалить
			cin.getline(buf, maxlen);
			i = D.find(buf);
			if (i == D.end()) cout << "Not found.\n";
			else					// Ключ найден
				if (ch == '?')		//Команда 'Найти'
					cout << "Number: " << (*i).second << endl;
				else				//Команда 'Удалить'
				{
					delete[](*i).first; D.erase(i);
				}
			break;
		case '!':					//добавить (или обновить)
			cin >> nr;
			if (cin.fail())
			{
				cout << "Usage: !number name\n";
				cin.clear(); cin.getline(buf, maxlen);
				break;
			}
			cin.get();				//Пропусть пробел
			cin.getline(buf, maxlen);
			i = D.find(buf);
			if (i == D.end())
			{
				p = new char[strlen(buf) + 1];
				strcpy(p, buf);
				D(p) = nr;
			}
			else (*i).second = nr;
			break;
		case'*':
			for (i = D.begin(); i != D.end(); i++)
				cout << setw(9) << (*i).second << " "
				<< (*i).first << endl;
			break;
		case'=':
			ofstr.open("phone.txt");
			if (ofstr)
			{
				for (i = D.begin(); i != D.end(); i++)
					ofstr << setw(9) << (*i).second << " "
					<< (*i).first << endl;
				ofstr.close();
			}
			else cout << "Cannot open output file.\n";
			break;
		case'#': break;
		default:
			cout << "Use: * (list), ? (find), = (save), "
				"/  (delete), ! (insert), or # (exit).\n";
			cin.getline(buf, maxlen);
			break;
		}
		if (ch == '#') break;
	}
}

int main()
{
	directype D;
	ReadInput(D);
	ShowCommands(D);
	ProcessCommands(D);
	for (directype::iterator i = D.begin(); i != D.end();
		++i) delete[](*i).first;

	return 0;

}

===========================================================

// mapint.cpp: Быстрая вставка в словарь

#include <map>

typedef map<int, double, less<int> > maptype;

int main()
{
	maptype S;
	maptype::iterator i = S.end();
	for (int k = 1; k <= 10; k++)
	{
		i = S.insert(i, maptype::value_type(k, 1.0 / k));
	}
	
	for (int k = 1; k <= 10; k++)							// now
	{														// now
		i = S.find(k);										// now
															// now
		cout << (*i).first << " " << (*i).second << endl;	// now
	}														// now
	
	cout << endl << endl;
	i = S.find(4);
	cout << (*i).second << endl;	//Вывод: 0.25
	return 0;
}

=================================================================


#include <string>

int main()
{
	//string s, t;
	string s(5, 'A');
	cout << s << endl;


	
//	s = "ABC";
//	t = "DEFGH";
//	s = t;		// s = "DEFGH"
//	s = 'A';	// s = "A"
	

	return 0;
}

================================================================ =



#include <iostream>
#include <string>

//using namespace std;

int main()
{
	string s(5, 'A'), t("BC"), u;
	u = s + t;
	cout << "u = s + t = " << u << endl;
	cout << "u.size() = " << u.size() << endl;
	cout << "u[6] = " << u[6] << endl;
	cout << "Enter two new strings s and t:\n";
	cin >> s >> t;
	cout << "s.size() = " << s.size() << endl;
	cout << (s < t ? "s < t" : "s >= t");
	cout << endl;

	return 0;
}

===========================================================


#include <iostream>
#include <string>
#include <list>
#include <algorithm>

int main()
{
	string s("One"), t("Two"), u("Three");
	list<string> L;
	L.push_back(s);
	L.push_back(t);
	L.push_back(u);	
	string a[3];
	copy(L.begin(), L.end(), a);
	for (int k = 0; k < 3; k++)
		cout << a[k] << endl;

	return 0;
}

====================================================================

// map2a.cpp: Вторая версия телефонного справочника, использующая тип "string".

#include<fstream>
#include<iomanip>
#include<stdlib.h>
#include<string>
#include<map>

												// !
typedef map<string, long, less<string> > directype;

// Прочитать все символы до '\n' и сохранить их в str,
// за исключением '\n', котрый будет прочитан, но не сохранен.

void getaline(istream &is, string &str)
{
	char ch;
	str = " ";									// !
	for (; ;)
	{
		is.get(ch);
		if (is.fail() || ch == '\n') 
			break;
		str += ch;
	}
}

void ReadInput(directype &D)
{
	ifstream ifstr("phone.txt");
	long nr;
	string str;									// !
	if (ifstr)
	{
		cout << "Entries read from file phone.txt:\n";
		for (; ;)
		{
			ifstr >> nr;
			ifstr.get(); // пропустить пробел
			getline(ifstr, str);				// !
			if (!ifstr) 
				break;
			cout << setw(9) << nr << " " << str << endl;
			D[str] = nr;							// !
		}
	}
	ifstr.close();
}

void ShowCommands()
{
	cout <<
		"Commands:  ? name        : find phone number,\n"
		"           / name        : delete\n"
		"           ! number name : insert (or update)\n"
		"           *             : list whol phonebook\n"
		"           =             : save in file\n"
		"           #             : exit" << endl;
}

void ProcessCommands(directype &D)
{
	ofstream ofstr;
	long nr;
	string str;
	char ch;
	directype::iterator i;
	for (; ;)
	{
		cin >> ch;	//Пропустить пустые символы
					//и прочесть ch
		switch (ch)
		{
		case '?': 
		case '/':			// найти или удалить
			getaline(cin, str);
			i = D.find(str);					// !
			if (i == D.end()) 
				cout << "Not found.\n";
			else					// Ключ найден
				if (ch == '?')		//Команда 'Найти'
					cout << "Number: " << (*i).second << endl;
				else				//Команда 'Удалить'
					D.erase(i);					// !
			break;
		case '!':					//добавить (или обновить)
			cin >> nr;
			if (cin.fail())
			{
				cout << "Usage: !number name\n";
				cin.clear(); 
				getaline(cin, str);				// !
				break;
			}
			cin.get();				//Пропусть пробел
			getaline(cin, str);
			D[str] = nr;						// !
			break;
		case'*':
			for (i = D.begin(); i != D.end(); i++)
				cout << setw(9) << (*i).second << " "
				<< (*i).first << endl;
			break;
		case'=':
			ofstr.open("phone.txt");
			if (ofstr)
			{
				for (i = D.begin(); i != D.end(); i++)
					ofstr << setw(9) << (*i).second << " "
					<< (*i).first << endl;
				ofstr.close();
			}
			else cout << "Cannot open output file.\n";
			break;
		case'#': 
			break;
		default:
			cout << "Use: * (list), ? (find), = (save), "
				"/  (delete), ! (insert), or # (exit).\n";
			getaline(cin, str);
			break;
		}
		if (ch == '#') break;
	}
}

int main()
{
	directype D;
	ReadInput(D);
	ShowCommands();
	ProcessCommands(D);

	return 0;						// !
}

=========================================================


#include <vector>
#include <math.h>

int main()
{
	cout <<
		"To generate all prime number < N, enter N: ";
	long N, i, sqrtN, count = 0, j;
	cin >> N;
	sqrtN = int(sqrt(N)) + 1;
	vector<bool> S(N, true);

	// Вначале все S[i] равны true.
	// S[i] = false только и тогда
	// мы обнаруживаем, что i не есть простое.

	for (i = 2; i < sqrtN; i++)
		if(S[i])
			for(int j = i * i; j < N; j += i)
				S[j] = false;
	
	for (i = 2; i < N; i++)
		if (S[i])
		{
			j = i;
			count++;
		}
	cout << "There are " << count
		<< " prime numbers less than N.\n";
	cout << "Largest prime number less than N is "
		<< j << "." << endl;

	return 0;
}

======================================================


// capacity.cpp: Функция-член capacity
//						для векторов

#include<iomanip>
#include<vector>

int main()
{
	vector<int> v;
	vector<int>::size_type n0 = 12345, n1;
	cout << "v.size() v.capasity()\n";

	for (long i = 0L; i < 100000L; i++)
	{
		n1 = v.capacity();
		if (n1 != n0)
		{
			cout << setw(8) << v.size() << "     "
				<< setw(8) << n1 << endl;
			n0 = n1;
		}
		v.push_back(123);  //  v.size() увеличивается на 1
	}
	return 0;
}

======================================================



// list1.cpp: Функция-члены класса list: sort и unigue

#include<list>
#include <iterator> 

void out(const char *s, const list<int> &L)
{
	cout << s;
	copy(L.begin(), L.end(), ostream_iterator<int>(cout, " "));
	cout << endl;
}

int main()
{
	list<int> L(5, 123);
	L.push_back(100);
	L.push_back(123);
	L.push_back(123);
	out("Initial contents: ", L);
	L.unique();
	out("After L.unique(): ", L);
	L.sort();
	out("After L.sort: ", L);

//	void splice(iterator position, list<T>& x);

	
	return 0;
}

===========================================


// splice.cpp: Сцепка

#include<list>
#include <iterator>

int main()
{
	list<int> L;
	list<int>::iterator i, j1, j2, j;
	for (int k = 10; k <= 80; k += 10)
	{
		L.push_back(k);
		j = L.end();
		if (k == 20)
			j1 = --j;
		else
			if (k == 50)
				j2 = --j;
			else
				if (k == 70)
					i = --j;
	}
	L.splice(i, L, j1, j2);
	copy(L.begin(), L.end(),
		ostream_iterator<int>(cout, " "));
	cout << endl;

	return 0;
}

========================================== =


// remove.cpp Функция член-класса для list

#include<list>
#include <iterator>

void out(const char *s, const list<int> &L)
{
	cout << s;
	copy(L.begin(), L.end(), ostream_iterator<int>(cout, " "));
	cout << endl;
}

int main()
{
	list<int> L;
//	list<int>::iterator new_end;
	L.push_back(1); L.push_back(4); L.push_back(1);
	L.push_back(3); L.push_back(1); L.push_back(2);
	
	out("Initial sequence L:\n", L);
	L.remove(1);
	out("After L.remove(1):\n", L);

	return 0;
}

========================================== =


// lstmerge.cpp: Объединение списков
//				с помощью функции-члена merge

#include<list>
#include <iterator>

void out(const char *s, const list<int> &L)
{
	cout << s;
	copy(L.begin(), L.end(), ostream_iterator<int>(cout, " "));
	cout << endl;
}

int main()
{
	list<int> L1, L2, l3;
	list<int>::iterator new_end;
	L1.push_back(10); L1.push_back(20); L1.push_back(30);
	L2.push_back(15); L2.push_back(35);

	out("Initial sequence L1:\n", L1);
	out("Initial sequence L1:\n", L2);
	L1.merge(L2);
	out("After L1.merge(L2):\n", L1);

	return 0;
}
===========================================================


// vector.cpp: Вектор векторов

#include<iostream>
#include<vector>

int main()
{
	vector<int> v;
	v.push_back(8); v.push_back(9);
	vector<vector<int> > A;
	A.push_back(v);
	A.push_back(v);
	A.push_back(v);
	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 2; j++)
			cout << A[i][j] << " ";
		cout << endl;
	}
	return 0;
}

========================================================== =


// vector.cpp: Вектор указателей

#include<iostream>
#include<vector>

typedef vector<int> vecint;

int main()
{
	vector<vecint*> A;
	int a[2] = { 8, 9 };
	A.push_back(new vecint(a, a + 2)); 
	A.push_back(new vecint(a, a + 2));
	A.push_back(new vecint(a, a + 2));

	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 2; j++)
			cout << (*A[i])[j] << " ";
		cout << endl;
	}
	delete A[0]; delete A[1]; delete A[2];

	return 0;
}

========================================================== =


// vector.cpp: Вектор член класса

#include<vector>
#include<numeric>

template<class eltype>
class objtype
{
public:
	objtype(int n = 0) : a(n) {}
	vector<eltype> a;
};

int main()
{
	int n, i;
	double s = 0;
	cout << "Enter n: ";
	cin >> n; // n is a positive integer
	objtype<double> x(n);
	for (i = 0; i < n; i++)
		x.a[i] = i;
	s = accumulate(x.a.begin(), x.a.end(), s);
	cout << s << " = " << double(n - 1) * n / 2 << endl;

	return 0;
}

========================================================== =
*/

// simple.cpp: Не нужен ни конструктор корирования,
//						ни оператор присваивания

#include<vector>
#include<numeric>
#include<iterator>

template<class eltype>
class objtype
{
public:
	objtype(int n = 0) : a(n , 0) {}
	vector<eltype> a;
};

int main()
{
	int i;
	double s;
	objtype<double> x(3), y(x);
//	Или, если использовать присваивание,
//	а не инициализацию:
//	objtype<double> x(3), y;
//	y = x;
	x.a[1] = 123;

	copy(x.a.begin(), x.a.end(),
		ostream_iterator<double>(cout, " "));
	cout << endl;
	copy(y.a.begin(), y.a.end(),
		ostream_iterator<double>(cout, " "));
	cout << endl;

	return 0;
}
