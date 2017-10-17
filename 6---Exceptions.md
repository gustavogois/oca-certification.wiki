# Understanding Exception Types

Object <- Throwable <- Exception <- RuntimeException
Throwable <- Error

- Error means something went so horribly wrong that your program should not attempt to recover from it. For example, the disk drive “disappeared.” These are abnormal conditions that you aren't likely to encounter.
- A runtime exception is defined as the RuntimeException class and its subclasses. Runtime exceptions tend to be unexpected but not necessarily fatal. For example, accessing an invalid array index is unexpected. Runtime exceptions are also known as unchecked exceptions.
- A checked exception includes Exception and all subclasses that do not extend RuntimeException. Checked exceptions tend to be more anticipated—for example, trying to read a file that doesn't exist. Checked exceptions? What are we checking? Java has a rule called the handle or declare rule. For checked exceptions, Java requires the code to either handle them or declare them in the method signature.

# Throwing an Exception

- The OCA exam is limited to exceptions that someone else has created.
- On the OCA exam, the vast majority of questions have a choice about not compiling and about throwing an exception. Pay special attention to code that calls a method on a null or that references an invalid array or ArrayList index. If you spot this, you know the correct answer is that the code throws an exception.
- The second way for code to result in an exception is to explicitly request Java to throw one. 
- The throw keyword tells Java you want some other part of the code to deal with the exception.
- When creating an exception, you can usually pass a String parameter with a message or you can pass no parameters and use the defaults
- These rules are very important:
<table>
<tr><td>Type<td> How to recognize </td><td>Okay for program to catch? </td><td>Is program required to handle or declare? </td></tr>
<tr><td>Runtime exception</td><td> Subclass of RuntimeException </td><td>Yes </td><td>No</td></tr>
<tr><td>Checked exception </td><td>Subclass of Exception but not subclass of RuntimeException </td><td>Yes </td><td>Yes </td></tr>
<tr><td>Error </td><td>Subclass of Error </td><td>No </td><td>No </td></tr>
</table>
