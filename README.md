# SBR-Data-Analysis
Descriptive analysis of session length, item frequency, and category coverage across Diginetica, Yoochoose, and Retail Rocket datasets.
Hồ sơ dữ liệu SBR: Phân tích độ dài phiên, tần suất Item và độ phủ Category
1. Giới thiệu
Dự án thực hiện phân tích mô tả ba bộ dữ liệu tương tác thương mại điện tử thường được sử dụng trong nghiên cứu Session-Based Recommendation (SBR):
- Diginetica
- Yoochoose
- Bán lẻ Rocket
Mục tiêu là xây dựng hồ sơ dữ liệu có thể tái lập, tập trung vào ba khía cạnh:
1. Session: độ dài phiên, phân phối phiên và tỷ lệ phiên ngắn.
2. Item: tần suất xuất hiện của sản phẩm và mức độ tập trung tương tác.
3. Category: độ phủ danh mục sản phẩm, quy mô Category và số Category xuất hiện trong mỗi Session.
Dự án so sánh đặc trưng dữ liệu trước và sau tiền xử lý, đồng thời áp dụng một hàm thống kê dùng chung để bảo đảm các chỉ tiêu được tính theo cùng một quy ước.
Phạm vi của dự án là phân tích và chẩn đoán dữ liệu. Dự án không đề xuất một phương pháp cold-start mới và không tập trung vào huấn luyện, đánh giá hiệu năng mô hình gợi ý.

2. Mục tiêu nghiên cứu
- Mô tả phân phối độ dài Session và xác định mức độ phổ biến của các Session ngắn.
- Mô tả phân phối tần suất Item, nhận diện các Item hiếm và đặc điểm phân phối lệch phải.
- Đánh giá Category coverage ở cấp Interaction, Item và Session.
- Đo lường sự thay đổi cấu trúc dữ liệu sau quá trình lọc lặp.
- So sánh ba bộ dữ liệu trong cùng một khung chỉ tiêu, đồng thời ghi rõ các khác biệt về cách hình thành Session và ánh xạ Category.
- Kiểm tra khả năng tái lập và tính nhất quán của kết quả thống kê.
3. Dữ liệu sử dụng
Bộ dữ liệu	Tập dữ liệu phân tích	Đặc điểm xử lý chính
Diginetica	Tập tương tác được chuẩn bị từ dữ liệu Diginetica	Sử dụng session_id, item_id và category_id đã ánh xạ
Yoochoose	Tập 1/64 gồm các Session có thời điểm kết thúc mới nhất	Chọn theo session_end; chuẩn hóa category_raw thành Category hợp lệ trong khoảng 1–12
Bán lẻ Rocket	Tập tương tác được phân Session từ dữ liệu sự kiện	Cắt Session theo khoảng cách thời gian; visitorid chỉ dùng để phân đoạn Session và được loại khỏi dữ liệu phân tích


3.1. Lưu ý về Category
Nguồn Category của ba bộ dữ liệu không hoàn toàn giống nhau:
- Diginetica: dùng category_id đã được ánh xạ trong dữ liệu phân tích.
- Yoochoose: chỉ giữ các giá trị category_raw chuyển được sang số nguyên và nằm trong khoảng 1–12; các giá trị khác được chuyển thành NULL.
- Bán lẻ Rocket: Category được ánh xạ từ metadata của Item.
Các dòng thiếu Category không bị loại chỉ để tăng độ phủ. Chúng vẫn được giữ trong tập tương tác và được tính vào các chỉ tiêu Category coverage.

Vì hệ Category của từng nguồn khác nhau, số lượng Category tuyệt đối giữa các dataset không nên được diễn giải như các nhãn thuộc cùng một taxonomy.
4. Quy trình tiền xử lý
Quy trình lọc chính sử dụng hai điều kiện:
1. Loại các Session có ít hơn 2 tương tác.
2. Loại các Item có tần suất xuất hiện nhỏ hơn 5.
Hai điều kiện được áp dụng lặp lại cho đến khi tập dữ liệu hội tụ, tức số lượng tương tác không còn thay đổi theo tiêu chí dừng đã triển khai trong notebook.
4.1. Khác biệt theo dataset
- Diginetica: áp dụng lọc lặp Session và Item trên tập tương tác đã chuẩn hóa.
- Yoochoose: chọn 1/64 Session theo session_end mới nhất, sau đó áp dụng quy trình lọc lặp.
- Retail Rocket: tạo Session từ sự kiện theo ngưỡng thời gian 30 phút, sau đó áp dụng cùng nguyên tắc lọc lặp.
4.2. Thử nghiệm bổ sung Retail Rocket
Ngoài nhánh chính 30 phút, dự án có thử nghiệm độ nhạy với ngưỡng cắt Session 60 phút. Hai nhánh được tạo từ cùng nguồn sự kiện; thay đổi ngưỡng thời gian có thể làm thay đổi ranh giới Session và tập dữ liệu còn lại sau lọc.

Trong quá trình phân đoạn Retail Rocket, visitorid chỉ được sử dụng để xác định ranh giới Session và không được giữ làm khóa người dùng trong dữ liệu phân tích cuối cùng.
5. Thống kê dùng chung
Mã nguồn của hàm thống kê được lưu tại:

code/sbr_statistics.py

Hàm sbr_statistics() nhận kết nối DuckDB và một truy vấn SQL trả về ba trường chuẩn hóa:
Trường	Ý nghĩa
session_id	Phiên làm việc Mã
item_id	Mã sản phẩm
category_id	Danh mục Ma; cho phép NULL


Cách tạo hoặc ánh xạ ba trường này có thể khác nhau giữa các dataset. Tuy nhiên, sau khi chuẩn hóa, các thống kê được tính bằng cùng một hàm.

5.1. Các nhóm chỉ tiêu
Nhóm	Chỉ tiêu chính
Tổng quan	Tương tác, Phiên làm việc, Mục, Danh mục, Bao phủ danh mục
Độ dài Session	Mean, Medin, P90, Min, Max, độ lệch chuẩn và tỷ lệ Session dưới 5 tương tác
Tần suất Item	Mean, Medin, Q1, Q3, Min, Max và số Item có tần suất dưới 5
Quy mô Category	Số Category, số Item mỗi Category, các thống kê phân vị và Top 10
Category trong Session	Số Category phân biệt mỗi Session, Mean, Median, P90 và tỷ lệ Session có 0, 1 hoặc nhiều Category


5.2. Quy ước tính toán
- Median được tính bằng MEDIAN.
- P90 được tính bằng QUANTILE_CONT(0.90).
- Độ lệch chuẩn dùng STDDEV_POP.
- Category được đếm theo các giá trị khác NULL.
- Category coverage được tính trên dữ liệu giữ nguyên các Interaction thiếu Category.
- Tỷ lệ Session dưới 5 được tính trên số Session có độ dài nhỏ hơn 5 interactions.
- Tần suất Item được tính từ số lần Item xuất hiện trong tập tương tác đang phân tích.

5.3. Bốn bảng phân phối
Hàm chung tạo bốn bảng phân phối:
1. session_length: phân phối độ dài Session.

2. item_frequency: phân phối tần suất Item.

3. category_size: phân phối số Item trong mỗi Category.

4. categories_per_session: phân phối số Category phân biệt trong mỗi Session.
Hàm đồng thời kiểm tra tổng số đối tượng trong từng bảng phân phối và tổng tỷ lệ. Các bảng phân phối được kiểm tra phải có tổng tỷ lệ xấp xỉ 100%.
6. Kết quả tổng quan trước và sau tiền xử lý
Các số liệu dưới đây là kết quả thống kê đã chạy trên các tập dữ liệu của dự án.
Bộ dữ liệu	Giai đoạn	Tương tác	Các buổi thu âm	Các vật phẩm	Danh mục
Diginetica	Trước đây	1.235.380	310.324	122.993	1.208
Diginetica	Sau	989.204	204.061	42.171	974
Yoochoose 1/64	Trước đây	493.789	144.527	18.209	12
Yoochoose 1/64	Sau	432.094	100.134	8.194	12
Bán lẻ Rocket 30 phút	Trước đây	2.756.101	1.761.675	235.061	1.139
Bán lẻ Rocket 30 phút	Sau	1.179.385	320.044	48.329	958


6.1. Một số kết quả đáng chú ý
- Diginetica: Median độ dài Session tăng từ 3 lên 4; tỷ lệ Session dưới 5 interactions giảm từ khoảng 70,11% xuống 61,21%. Category coverage ở cấp Interaction là 100% trong cả hai giai đoạn.
- Yoochoose: Median độ dài Session tăng từ 2 lên 3; tỷ lệ Session dưới 5 interactions giảm từ khoảng 80,49% xuống 72,99%. Theo quy tắc Category 1–12, tỷ lệ Interaction có Category hợp lệ thay đổi từ khoảng 38,98% xuống 36,48%.
- Bán lẻ Rocket 30 phút: Median độ dài Session tăng từ 1 lên 2; tỷ lệ Session dưới 5 interactions giảm từ khoảng 96,40% xuống 82,19%. Tỷ lệ Interaction có Category tăng từ khoảng 76,16% lên 80,30%.
Các kết quả mô tả sự thay đổi của tập dữ liệu sau lọc; chúng không tự thân chứng minh chất lượng của một mô hình gợi ý.
6.2. Thử ngưỡng nghiệm 30 và 60 phút của Retail Rocket
Chỉ tiêu sau lọc	30 phút	60 phút
Các buổi thu âm	320.044	322.606
Tương tác	1.179.385	1.213.926
Các vật phẩm	48.329	49.396
Mean độ dài Session	3,685	3,763
Trung vị / P90	2 / 6	2 / 6
Độ lệch chuẩn	5,037	6,293
Các phiên dưới 5 tương tác	82,19%	82,00%
Độ dài Session tối đa	304	306


Kết quả cho thấy Median, P90 và tỷ lệ Session ngắn gần như không đổi, trong khi độ lệch chuẩn và phần đuôi dài khác biệt rõ hơn. Đây là thử nghiệm độ nhạy đối với ngưỡng phân đoạn Session, không phải một phương pháp tiền xử lý mới.
7. Cấu trúc thư mục dự án
Cấu trúc thư mục làm việc được tổ chức như sau:

SBR_Data_Analysis/

├── code/

│   └── sbr_statistics.py

├── documentation/

├── notebooks/

│   ├── SBR_Diginetica.ipynb

│   ├── SBR_Yoochoose.ipynb

│   └── SBR_RetailRocket.ipynb

├── raw_data/

│   ├── diginetica/

│   ├── yoochoose/

│   └── retail rocket/

├── intermediate/

├── processed/

├── references/

└── results/

    ├── figures/
    
    ├── logs/
    
    └── tables/
    
Tên file notebook thực tế có thể khác đôi chút so với tên minh họa trong cây thư mục.
8. Cách sử dụng hàm thống kê
Môi trường ban đầu được triển khai trên Google Colab. Sau khi đưa thư mục code/ vào Python path và bảo đảm đã cài các thư viện cần thiết, có thể import hàm:
from sbr_statistics import sbr_statistics
Ví dụ gọi hàm khi truy vấn đã trả về ba trường chuẩn hóa:

stats = sbr_statistics(

    con,
    """
    SELECT
        session_id,
        item_id,
        category_id
    FROM your_normalized_source
    """,
    dataset_name="Example",
    stage="Before"
    
)

display(stats["summary"].T)

session_distribution = stats["distributions"]["session_length"]

item_distribution = stats["distributions"]["item_frequency"]

category_distribution = stats["distributions"]["category_size"]

category_session_distribution = stats["distributions"]["categories_per_session"]

your_normalized_source là tên bảng hoặc truy vấn ví dụ, cần được thay bằng nguồn dữ liệu thực tế trong notebook.
9. Kết quả và sản phẩm bàn giao
Các thành phần chính của dự án:
- Ba notebook phân tích riêng cho Diginetica, Yoochoose và Retail Rocket.
- Hàm thống kê dùng chung sbr_statistics.py.
- Các bảng thống kê, bảng phân phối và log tiền xử lý.
- Các biểu đồ mô tả Session, Item và Category.
- Kết quả so sánh Before/After và thử nghiệm ngưỡng Session 30/60 phút của Retail Rocket.
10. Giới hạn và lưu ý
- Các bộ dữ liệu có cách hình thành Session và cấu trúc Category khác nhau; việc chuẩn hóa tên cột không làm cho ý nghĩa taxonomy giữa chúng trở nên đồng nhất.
- Yoochoose chỉ sử dụng các Category hợp lệ trong khoảng 1–12 theo quy tắc của dự án.
- Category NULL được giữ lại để phản ánh độ phủ thực tế, do đó các thống kê Category có thể có mẫu số khác với thống kê Session hoặc Item.
- Thử nghiệm Retail Rocket 60 phút là nhánh phân tích bổ sung; cần phân biệt với nhánh chính 30 phút.
- Kết quả có thể khác nghiên cứu đã công bố nếu khác phiên bản dữ liệu, phạm vi sự kiện, cách ánh xạ Category hoặc quy tắc tiền xử lý. Các khác biệt cần được giải thích thay vì điều chỉnh số liệu để khớp.
- Repository không nên chứa dữ liệu gốc hoặc tệp có điều khoản phân phối hạn chế. Người sử dụng cần tự tải dữ liệu từ nguồn được cấp phép và tuân thủ điều khoản tương ứng.
11. Định hướng phát triển
Một số hướng có thể mở rộng từ hồ sơ dữ liệu hiện tại:
- Phân tích mức độ tập trung tương tác theo nhóm Item phổ biến.
- Đánh giá mức độ lệch và đuôi dài của phân phối Item.
- Phân tích sâu hơn mức độ tập trung và quy mô Category.
- Đối chiếu khác biệt về tiền xử lý với các nghiên cứu SBR đã công bố.
- Bổ sung phân tích thống kê hoặc kiểm định phù hợp nếu có câu hỏi nghiên cứu cụ thể.
Từ khóa: Đề xuất dựa trên phiên, SBR, Diginetica, Yoochoose, Retail Rocket, Thời lượng phiên, Tần suất sản phẩm, Phạm vi danh mục, Tiền xử lý dữ liệu, DuckDB, Python.
