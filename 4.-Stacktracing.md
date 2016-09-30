# What is a Stacktrace?

A stacktrace is a very helpful debugging tool. It shows you the call stack (meaning, the stack of functions that were called up to that point) at the time an uncaught exception was thrown (or the time the stacktrace was generated manually). This is very useful because it doesn't only show you where the error happened, but also how the program ended up in that place of the code. This leads over to the next question:

## What is an Exception?

An Exception is what the Runtime Environment uses to tell you that an error occurred. Popular examples are NullPointerException, IndexOutOfBoundsException or ArithmeticException. Each of these are caused when you try to do something that is not possible. For example, a NullPointerException will be thrown when you try to dereference a Null-object:

    Object a = null;
    a.toString();    //this line throws a NullPointerException

    Object[] b = new Object[5];
    System.out.println(b[10]);    //this line throws an IndexOutOfBoundsException,
                              //because b is only 5 elements long
    int ia = 5;
    int ib = 0;
    ia = ia/ib;                      //this line throws an  ArithmeticException with the 
                              //message "/ by 0", because you are trying to
                              //divide by 0, which is not possible.

## How to deal with Stacktraces/Exceptions?

At first, find out what is causing the Exception. Try googleing the name of the exception to find out, what is the cause of that exception. Most of the time it will be caused by incorrect code. In the given examples above, all of the exceptions are caused by incorrect code. So for the NullPointerException example you could make sure that a is never null at that time. You could, for example, initialize a or include a check like this one:

    if (a!=null) {
        a.toString();
    }
This way, the offending line is not executed if a==null. Same goes for the other examples.

Sometimes you can't make sure that you don't get an exception. For example, if you are using a network connection in your program, you cannot stop computer from loosing the internet connection (e.g. you can't stop the user from disconnecting the computer's network connection). In this case the network library will probably throw an exception. In this case, you should catch the exception and handle it. This means, in the example with the network connection, you should use this to try to reopen the connection or notify the user or something like that. Also, whenever you use catch, always catch only the exception you want to catch, do not use broad catch statements like catch (Exception e) that would catch all exceptions. This is very important, because otherwise you might accidentally catch the wrong exception and react in the wrong way.

    try {
        Socket x = new Socket("1.1.1.1", 6789);
        x.getInputStream().read()
    } catch (IOException e) {
        System.err.println("Connection could not be established, please try again later!")
    }
## Why should I not use catch (Exception e)?

Let's use a small example to show why not to just catch all Exceptions:

    int mult(Integer a,Integer b) {
        try {
            int result = a/b
            return result;
        } catch (Exception e) {
            System.err.println("Error: Division by zero!");
            return 0;
        }
    }

What this code is trying to do is to catch the ArithmeticException caused by a possible division by 0. But what it also catches is a possible NullPointerException that is thrown if a or b are null. This means, you might get a NullPointerException but you'll treat it as an ArithmeticException and probably do the wrong thing. In the best case you still miss that there was a NullPointerException. Stuff like that makes debugging much harder, so don't do that.

### TLDR

Figure out what is the cause of the exception and fix it, so that it doesn't throw the exception at all.
If 1. is not possible, catch the specific exception and handle it.
Never just add a try/catch for any exception and then just ignore the exception! Don't do that!
Never use catch (Exception e), always catch specific Exceptions. That will save you a lot of headaches.


Have fun reading :)

- Armaan