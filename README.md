# Project Simulator
#include <iostream>
#include <string>
#include <stack>
using namespace std;

enum State { q0, q1, q2, DEAD };

bool DFA(string s) {
    State state = q0;

    for (char ch : s)
        {
        if (ch == 'a')
            state = q1;

        else if (ch == 'b')
            {
            if (state == q1)
                state = q2;
            else
                state = q0;
        }
        else
            state = DEAD;

        if (state == DEAD)
            return false;
    }

    return state == q2;
}

bool Parser(string s)
{
    stack<char> st;

    st.push('$');
    st.push('S');

    s += '$';

    int i = 0;

    while (!st.empty())
        {
        char top = st.top();
        st.pop();

        if (top =='S')
            {
            if (s[i]=='a')
                {
                st.push('S');
                st.push('a');
            }
            else if (s[i] == 'b')
             {
                st.push('b');
            }
            else
                return false;
        }
        else if (top == s[i])
            {
            i++;
        }
        else
            return false;
    }

    return true;
}

int main() {
    string s;

    cout << "Enter string: ";
    cin >> s;

    if (DFA(s) && Parser(s))
        cout << "Accepted";
    else
        cout << "Rejected";

    return 0;
}


