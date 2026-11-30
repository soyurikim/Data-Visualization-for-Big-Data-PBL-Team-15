# 분석 데이터
AI-Hub의 [속성기반 감정분석 데이터](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71603)에서 쇼핑몰 → 화장품 → 스킨케어 라벨링 데이터를 사용했다. 해당 페이지의 이용 절차에 따라 Training과 Validation의 라벨링 ZIP을 내려받는다.

| 입력 | JSON 파일 수 |
|---|---:|
| TL_쇼핑몰_02.화장품_2-1.스킨케어 ZIP | 120 |
| VL_쇼핑몰_02.화장품_2-1.스킨케어 ZIP | 15 |

두 ZIP을 압축 상태로 Colab에 업로드한다. 각 리뷰에서 본문(RawText), 제품명(ProductName), 평점(ReviewScore), 작성일(RDate), 속성별 감성 주석(Aspects)을 읽는다. TL·VL을 합친 뒤 제품 그룹을 기준으로 평가 데이터를 다시 나눈다.
