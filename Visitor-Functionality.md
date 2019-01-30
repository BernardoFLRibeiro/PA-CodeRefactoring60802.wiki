# Visitor Functionality

This component has only one function: visit every occurence of: a variable, method, etc of the class that is opened at the ProjectBrowser.

![](https://i.imgur.com/e8uHa5J.png)

There is three classes: 
* controlerVisitor
* visitor 
* parser

The controlerVisitor is called from the RefactorView java class after the user clicks the rename button. Then it will combine the parser and the visitor to capture every occurence that matches with the text selected and returns a list with every occurence to the RefactorView.


The visitor have the following ASTNodeVisitors:

* TypeDeclaration
* SingleVariableDeclaration
* VariableDeclarationFragment
* MethodDeclaration
* Assignment
* PostfixExpression
* PrefixExpression
* IfStatement
* WhileStatement
* EnhancedForStatement
* InfixExpression
* MethodInvocation
* ArrayAccess
* ArrayCreation
* ArrayInitializer