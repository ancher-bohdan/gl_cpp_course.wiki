setprecision(16) - точність чисел з плаваючою комою

Literals:

L - long
LL - long long

0nn - octal digits

static_cast<int>, dynamic_cast, reinterpred_cast

std::function = pointer to function

Widget w1; - default constructor
Widget w6 {10}  - parametric constructor (initialised list)
Widget W2 = w1 - copy constructor
Widget w3 {w1} - copy with type checking
Widget w4(10) - copy with casting
Widget w5 = std::move(w2) - move constructor
Widget w7; w7 = std::move(w3) - move assignment operator

//******* static binding *********//
class Widget {
public :
    void doSomething() {...}
}

class Widget2 : public Widget {
    void doSomething() {...}
}

Widget *w = new Widget2();
w->doSomething(); // from Widget class
//*********************************//

//******* dynamic binding *********//
class Widget {
public :
    virtual void doSomething() = 0;
}

class Widget2 : public Widget {
    void doSomething() {...}
}

Widget *w = new Widget2();
w->doSomething(); //from Widget2 class
//*********************************//


class A {
    A() : p(new int[20]) {}
    ~A() {delete []p; }
    
    int *p;
    
    A(A&& a) : p(a.p) {}
}

//!!!!!!!!!!!!!!!!!!!WARNING!!!!!!!!!!!!!!!!
{
    A a1;
    A a2 {std::move(a1)}
}
//WARNING!!!! destructor will be calling twice
