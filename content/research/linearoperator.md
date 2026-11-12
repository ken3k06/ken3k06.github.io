+++
date = '2026-09-10T15:55:04+07:00'
title = 'Toán tử tuyến tính'
toc = true
math = true 
draft = true 
+++




Bài này nhằm mục đích ghi chú và trình bày lại các khái niệm cũng như các công cụ toán học được sử dụng trong cơ học lượng tử. Bài sẽ không tập trung vào các khái niệm vật lý (vì người viết cũng không thực sự hiểu rõ) mà sẽ tập trung vào các tính toán giải tích. Ngoài ra đây cũng sẽ là phần kiến thức cần thiết để có trực giác đọc hiểu các khái niệm trong tính toán lượng tử. 

## Không gian metric

Metric có thể dịch là độ do, và nó cũng định nghĩa một độ đo trong tập hợp cho trước của nó. Ý tưởng để hình thành nên không gian metric đó là ta mong muốn xây dựng một không gian mà hai điểm bất kì thuộc không gian đó tồn tại một khoảng cách giữa chúng. Hai điểm ở đây có thể đơn giản là hai điểm nằm trên mặt phẳng hoặc ta có thể mở rộng khái niệm "điểm" ở đây sang hàm số, vector, ...

Định nghĩa không gian metric cụ thể như sau.



Cho $\displaystyle M$ là tập hợp khác rỗng, gồm các phần tử $\displaystyle x,y,z,...$ và một ánh xạ $\displaystyle r:M\times M\rightarrow [ 0,\infty )$ thỏa mãn các điều kiện sau: 

1. $\displaystyle r( x,y) =0$ khi và chỉ khi $\displaystyle x=y$

2. $\displaystyle r( x,z) \leqslant r( x,y) +r( y,z)$

3. $\displaystyle r( x,y) =r( y,x)$

Tập hợp $\displaystyle ( M,r)$ lúc này được gọi là không gian metric với $\displaystyle r$ là metric trong tập hợp đó. Trên một không gian bất kì có thể có nhiều metric khác nhau. 




Cho $\displaystyle ( M,r)$ là một không gian metric, xét phần tử $\displaystyle x_{0} \in M$ và $\displaystyle r >0$ là một số thực dương. Khi đó tập hợp tất cả các phần tử $\displaystyle x\in M$ thỏa mãn $\displaystyle r( x,x_{0}) < r$ được gọi là **tập hợp cầu mở** của phần tử $\displaystyle x_{0}$. Tương tự, tập hợp tất cả các phần tử $\displaystyle x\in M$ thỏa mãn $\displaystyle r( x,x_{0}) \leqslant r$ được gọi là **tập hợp cầu đóng** của phần tử $\displaystyle x_{0}$ và cuối cùng tập tất cả các phần tử $\displaystyle x\in M$ thỏa mãn $\displaystyle r( x,x_{0}) =r$ đuộc gọi là **mặt cầu** $\displaystyle r$ của phần tử $\displaystyle x_{0}$. 

## Chuỗi hội tụ 

Ta có định nghĩa như sau về dãy.



**Định nghĩa.** Một dãy trên không gian metric $\displaystyle ( M,r)$ là ánh xạ $\displaystyle x:\mathbb{N}\rightarrow M$. Kí hiệu $\displaystyle x_{n}$ là phần tử thứ $\displaystyle n$ của dãy $\displaystyle \{x_{n}\}$. Một dãy con của dãy $\displaystyle \{x_{n}\}$ là dãy $\displaystyle \{x_{n_{k}}\}$ mà ở đó các chỉ số $\displaystyle n_{k}$ thỏa mãn $\displaystyle n_{k+1}  >n_{k}$ với mọi $\displaystyle k\in \mathbb{N}$. 


Xét không gian metric $\displaystyle ( M,r)$. Dãy $\displaystyle \{x_{n}\} \subseteq M$ được gọi là hội tụ đến phần tử $\displaystyle x\in M$ nếu với mọi $\displaystyle \varepsilon  >0$, tồn tại số nguyên dương $\displaystyle N$ đủ lớn sao cho với mọi $\displaystyle n >N$ thì $\displaystyle r( x_{n} ,x) < \varepsilon $. Ta kí hiệu 

$$
\lim _{n\rightarrow \infty } x_{n} =x
$$

và gọi đây là giới hạn của dãy $\displaystyle \{x_{n}\}$.


Từ định nghĩa của dãy hội tụ, ta có thể hiểu $\displaystyle \lim _{n\rightarrow \infty } x_{n} =x$ khi và chỉ khi $\displaystyle \lim _{n\rightarrow \infty } r( x_{n} ,x) =0$. Hơn nữa, giới hạn của dãy hội tụ là duy nhất. Điều này có thể được chỉ ra từ bất đẳng thức tam giác như sau. Giả sử dãy $\displaystyle x_{n}$ có hai giới hạn là $\displaystyle x$ và $\displaystyle x'$ thì khi đó 

$$
\begin{equation*}
0\leqslant r( x,x') \leqslant r( x,x_{n}) +r( x_{n} ,x')\rightarrow 0
\end{equation*}
$$


Như vậy $\displaystyle x=x'$. 


## Dãy Cauchy 

**Định nghĩa.** Xét không gian metric $\displaystyle ( M,r)$. Dãy $\displaystyle \{x_{n}\} \subseteq M$ được gọi là dãy Cauchy (hay còn gọi là dãy cơ bản) nếu với mọi $\displaystyle \varepsilon  >0$ tồn tại $\displaystyle N\in \mathbb{N}$ đủ lớn sao cho với mọi $\displaystyle m,n >N$ thì $\displaystyle r( x_{m} ,x_{n}) < \varepsilon $.

 

 
