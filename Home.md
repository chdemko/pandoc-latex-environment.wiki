In the metadata block, specific set of classes can be defined to surround HTML `div` tag by a LaTeX environment.

Thus,

~~~
---                           
pandoc-latex-environment:
  test: [class1, class2]
---
<div class="class2 class1">content</div>
~~~

will be rendered in LaTeX format as

~~~  
\begin{test}

content

\end{test}
~~~
