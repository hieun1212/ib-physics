# Động lực học chất điểm
## Lực
Lực là một đại lượng vector đặc trưng cho tác dụng của vật này lên vật khác. Đơn vị của lực là Newton (N).

**Biểu diễn lực**: Lực được biểu diễn bằng một vector có:

- Gốc: là điểm đặt của lực
- Phương và chiều: là phương và chiều của lực
- Độ dài: biểu thị độ lớn của lực.

**Tổng hợp lực** là thay thế nhiều lực tác dụng đồng thời vào một vật bằng một lực có tác dụng giống hết như toàn bộ những lực ấy.
$$
  \vec{F} = \vec{F}_1 + \vec{F}_2 + \cdots + \vec{F}_n
$$
Lực thay thế này được gọi là *hợp lực*. Các lực được thay thế gọi là các *lực thành phần*.

Đối với trường hợp hai lực đồng quy, tổng hợp lực của chúng được biểu diễn bằng đường chéo của hình bình hành mà hai cạnh là những vector biểu diễn hai lực thành phần
$$
  \vec{F} = \vec{F}_1 + \vec{F}_2
$$
Ta luôn có $\vert F_1 - F_2 \vert \leq F \leq F_1 + F_2$.

- $F = \vert F_1 - F_2 \vert$ khi hai lực $F_1$ và $F_2$ ngược chiều.
- $F = F_1 + F_2$ khi hai lực $F_1$ và $F_2$ cùng chiều.

**Phân tích lực** là thay thế một lực ban đầu bằng hai hay nhiều lực tác dụng đồng thời và gây hiệu quả giống hệt nhu lực ấy.

![](images/decompose_force.svg){width=50%}

<!-- Bài tập -->
{{< include chap2_force/force.md >}}

## Các loại lực
Lực hấp dẫn: Là lực hút của hai vật bất kỳ. Lực hấp dẫn tỷ lệ với tích khối lượng của hai vật và tỷ lệ nghịch với bình phương khoảng cách giữa chúng.
$$
  F_{hd} = G \cdot \frac{m_1 m_2}{r^2}
$$
với $G$ là hằng số hấp dẫn, $G = 6.67 \cdot 10^{-11}$ Nm^2^/kg^2^.

Trọng lực là lực hấp dẫn mà Trái đất tác dụng lên vật:
$$
  P = mg
$$

Biểu thức gia tốc trọng trường
$$
  g = G \cdot \frac{M}{R + h}^2
$$
với $G$ là hằng số hấp dẫn, $M$ là khối lượng Trái đất, $R$ là bán kính Trái đất, $h$ là độ cao của vật so với mặt đất.

**Lực căng** là lực được sinh ra khi một vật, chẳng hạn như một sợi dây, bị kéo. Lực căng dây là kết quả của các liên kết điện từ giữa các phân tử vật chất cấu tạo nên sợ dây.

Trong đa số trường hợp, chúng ta sẽ giả định rằng sợi dây có khối lượng không đáng kể. Khi đó, lực căng $T$ sẽ như nhau tại mọi điểm trên sợi dây. Lực căng dây có chiều dọc theo sợi dây.

**Phản lực**. Khi một vật chạm vào một vật khác, luôn có một lực tương tác hoặc phản lực giữa hai vật. Lực này vuông góc với mặt phẳng tiếp xúc của hai vật.

**Lực cản** là lực làm cản trở chuyển động của một vật di chuyển trong một môi trường chất lỏng hoặc khí. Ví dụ như lực cản không khí khi xe di chuyển. Lực cản có chiều ngược với chiều chuyển động của vật và có độ lớn phụ thuộc vào tốc độ và hình dạng của vật. Tốc độ chuyển động càng lớn, lực cản càng lớn.

Lực đẩy archimedes. Khi vật được đặt trong một chất lỏng, vật sẽ chịu thêm tác động của một lực đẩy hướng lên. Lực này có độ lớn bằng với trọng lượng của phần chất lỏng bị vật chiếm chỗ.
$$
  F_A = \rho Vg
$$
với $\rho$ là khối lượng riêng của chất lỏng, $g$ là gia tốc trọng lượng, và $V$ là thể tích phần chất lỏng bị chiếm chỗ.

**Lực ma sát**

Lực ma sát là lực sinh ra khi một vật trượt trên một vật khác, và được gọi là lực ma sát động. Lực ma sát động có xu hướng cản trở chuyển động, chiều ngược với chiều chuyển động. Độ lớn lực ma sát động:
$$
  F_{ms} = \mu_d N
$$
với $\mu_d$ là hệ số ma sát động, $N$ là phản lực của mặt phẳng tác động lên vật.

Lực ma sát cũng sinh ra khi vật có xu hướng chuyển động dù chưa thực sự chuyển động, được gọi là lực ma sát tĩnh. Lực ma sát tĩnh có xu hướng giữ cho vật tiếp tục đứng yên, có chiều ngược với chiều của ngoại lực tác động. Độ lớn của ma sát nghỉ:
$$
  F_{msn} = \mu_n N
$$
với $\mu_n$ là hệ số ma sát nghỉ, $N$ là phản lực. Vì $\mu_n > \mu_d$ nên lực mà sát nghỉ luôn lớn hơn lực ma sát động, $F_{msn} > F_{ms}$.


## Định luật Newton

**Định luật I Newton**. Nếu một vật không chịu tác dụng của lực nào hoặc chịu tác dụng của các lực có hợp lực bằng $0$, thì nó giữ nguyên trạng thái đứng yên hoặc chuyển động thẳng đều.

Ta gọi vật không chịu tác dụng của vật nào khác là vật cô lập. Tuy nhiên, trên thực tế không có vật nào hoàn toàn cô lập.

**Định luật II Newton**. Gia tốc của một vật luôn cùng hướng với lực tác dụng lên vật. Độ lớn của vector gia tốc tỷ lệ thuận với độ lớn của vector lực tác dụng lên vật và tỷ lệ nghịch với khối lượng của vật.
$$
  \vec{a} = \frac{\vec{F}}{m} \qquad \text{hay} \qquad  \vec{F} = m \vec{a}
$$

**Định luật III Newton**. Khi vật A tác dụng lên vật B một lực, thì vật B cũng tác dụng trở lại vật A một lực. Hai lực này là hai lực trực đối.
$$
  \vec{F}_{AB} = -\vec{F}_{BA}
$$
Trong hai lực $\vec{F}_{AB}$ và $\vec{F}_{BA}$, ta gọi một lực là *lực tác dụng*, lực kia là *phản lực*.

Lưu ý rằng hai lực này không cân bằng nhau vì chúng tác dụng lên hai vật khác nhau. Lực tác dụng thuộc loại gì (hấp dẫn, đàn hồi, ma sát,...) thì phản lực cũng thuộc loại đó.

<!-- Bài tập -->
{{< include chap2_force/newton_laws.qmd >}}