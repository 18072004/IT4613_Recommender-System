# IT4613_Recommender-System
\## 1. Tổng quan

Đây là dự án xây dựng hệ gợi ý cho cuộc thi \[OTTO multi-objective recommender system](https://www.kaggle.com/competitions/otto-recommender-system). Nhiệm vụ của cuộc thi là gợi ý các sản phẩm sẽ được tương tác tiếp theo trong phiên trên sàn thương mại điện tử OTTO.

\## 2. Cấu trúc

Nhóm thực hiện bài tập này trên môi trường Kaggle notebook, vậy nên cách đơn giản nhất để chạy các notebook là sử dụng Kaggle (không cần tải dataset). Lưu ý cần chạy theo thứ tự, do output của notebook trước sẽ là input của notebook sau và cần điều chỉnh đường dẫn cho khớp.

\* create-matrix: Tạo ma trận đồng xuất hiện

\* train-sasrec: Huấn luyện mô hình SASRec

\* sasrec-feature: Xây dựng đặc trưng từ SASRec

\* train-xgb: Huấn luyện mô hình XGBoost

\* infer-xgb: Inference và tạo file submission

\## 3. Các dataset cần thiết

\* \[otto-chunk-data-inparquet-format](https://www.kaggle.com/datasets/columbia2131/otto-chunk-data-inparquet-format)

\* \[otto-full-optimized-memory-footprint](https://www.kaggle.com/datasets/radek1/otto-full-optimized-memory-footprint)

\* \[otto-train-and-test-data-for-local-validation](https://www.kaggle.com/datasets/radek1/otto-train-and-test-data-for-local-validation)
