# Vấn đề chuyển đổi lịch Julian
> Julian dates (abbreviated JD) are simply **a continuous count of days** and fractions since noon Universal Time on **January 1, 4713 BC** (on the 
Julian calendar). Almost 2.5 million days have transpired since this date. Julian dates are widely used as time variables within astronomical software.
>
> _**navi.mil**_

Hàm chuyển đổi `jdn()` sử dụng cả kiểu lịch **Gregorian** và lịch **Julian**. Trong đó lịch **Gregorian** đang được dùng ngày nay thay cho lịch **Julian** kể từ `15-10-1582` theo lịch **Gregorian**

JD | Gregorian proleptic | Julian proleptic
-- | -- | --
2299157 | 1582-10-11 | **1582-10-01**
2299158 | 1582-10-12 | **1582-10-02**
2299159 | 1582-10-13 | **1582-10-03**
2299160 | 1582-10-14 | **1582-10-04**
2299161 | **1582-10-15** | 1582-10-07
2299162 | **1582-10-16** | 1582-10-08

Bảng trên mô tả phép chuyển đổi từ jd -> solar date. Kể từ `jd = 2299162` sẽ lấy lịch **Gregorian**, tức 15-10-1582. Trong khi `jd < 2299162` thì sẽ sử dụng lịch **Julian**, tức 04-10-1582. Điều này cũng có nghĩa rằng không tồn tại ngày 05-10 đến ngày 14-10-1582