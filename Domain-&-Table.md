# Hanipman 도메인설계

### 프로젝트 기획
평범한 길거리 음식 배달주문 서비스를 만들 예정이다.  매장에서 음식을 주문할 수 있고 판매자가 매장을 등록하여 음식을 등록할 수 있다. 여기에 필요한 기능을 정리해보았다.
| 회원기능                                                         | 음식메뉴기능                                | 음식점기능                                                        | 주문기능                          |
|--------------------------------------------------------------|---------------------------------------|--------------------------------------------------------------|-------------------------------|
| * 회원(Member)<br>* 음식메뉴(Menu)<br>* 음식점(Restaurant)<br>* 주문(Order) | * 음식메뉴등록<br>* 음식메뉴정보수정<br>* 음식메뉴리스트조회 | * 음식 메뉴 등록<br>* 음식 메뉴 정보 수정<br>* 음식 메뉴 리스트 조회<br>* 음식 메뉴정보 상세조회 | * 음식주문<br>* 주문내역조회<br>* 주문 취소 |
> 요구사항
1) 음식점을 카테고리로 분류할 수 있다. (분식, 한식, 디저트 등)
2) 음식 주문 시 배송지를 입력할 수 있다.
3) 음식점별 주문 후 리뷰를 등록 할 수 있다.
4) 음식점별 찜 기능이 있어 회원이 즐겨찾기를 등록할 수 있다.
5) 음식점별 주문 최소금액이 존재한다.
6) 장바구니가 존재하여 주문전 주문할 내역을 담을 수 있다.


### 프로토타입
<img width="652" alt="image" src="https://github.com/f-lab-edu/Hanipman/assets/23074069/ba1f376e-fd0e-4f31-883c-315bafa9c725">
<img width="471" alt="image" src="https://github.com/f-lab-edu/Hanipman/assets/23074069/ce04e5c5-1b88-4a6b-a339-ab5b36b18af6">


### 도메인과 테이블 설계
> 도메인의 관계와 제약조건
* 회원은 여러 음식을 주문할 수 있다. 한번 주문할 때 여러 음식을 선택할 수 있다. [회원 - 주문 - 음식] 이 N:N:N 관계이다. 
> E-R 다이어그램

![Entity Relationship Diagram for Enrollment System](https://github.com/f-lab-edu/Hanipman/assets/23074069/05d9cd81-5dab-4d40-b100-59dc3fe94bf5)


> 도메인설계
1) 회원(Member) : 고유값(id), 이름(name), 주소(address), 주문리스트(orders) 
2) 주소(Address) - 값타입(임베디드타입) : 도시(city), 도로명(street), 우편번호(zipcode) 
3) 배달(Delivery) : 고유값(id), 해당 주문(Order), 주소(Address), 배달상태(DeliveryStatus)
4) 카테고리(Category) : 고유값(id), 카테고리명(name), 해당 매장리스트(stores)
5) 음식점(Store) : 고유값(id), 음식점명(name), 음식메뉴리스트(menus), 리뷰리스트, 찜리스트, 주문최소금액
6) 음식메뉴(Menu) : 고유값(id), 메뉴명(name), 가격(Price), 카테고리(category)
7) 주문메뉴(OrderMenu) : 고유값(id), 음식메뉴(menu), 주문(Order), 주문금액(orderPrice), 주문수량(count)
8) 주문(Order) : 고유값(id), 주문회원(Member), 주문메뉴리스트(orderMenus), 배달정보(Delivery), 주문날짜 (orderDate), 주문상태(orderStatus)