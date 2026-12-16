# intent.md

- 대상: crm_booking (github.com/kimdahye9263/crm_booking, clinic-booking-sample과 동일 내용)
- 작성: 읽기 결과와 인터뷰 기준, 2026-12-16

## 목적
- 가상 서비스 「클리닉예약」으로 하는 **기획 검토 실습**용 저장소다.
- 코드를 실행하지 않고 읽기만 한다. 병원·사람·연락처는 모두 가상이다.

## 검토 시나리오 (인터뷰 확정)
- 취소 마감 시간을 24시간에서 48시간으로 바꿀 때 영향 범위를 찾는다.
- 범위는 취소 규칙 관련만이다.
  - 포함: src/config/policy.js, src/features/booking/cancel.js, BookingDetail.js, MyBookings.js, src/i18n/ko.json, docs/terms.md 제7조, templates/sms/reminder.txt, templates/email/booking_confirm.html, templates/push/cancel_closed.txt
  - 제외: session.js(로그인 유지), admin/report.js(최근 통계), reminder/schedule.js의 발송 시점

## 확정된 판단
- 정확히 마감 시점(진료 24시간 전)에는 취소할 수 있다(포함).
  - 근거: ko.json cancel.notice, docs/terms.md 제7조 1항의 "~까지".
  - 현재 코드(cancel.js canCancel)는 `>`라서 이 시점에 취소 불가다. 코드와 불일치하므로 수정 후보다.
- MAX_ACTIVE_BOOKINGS(3), NO_SHOW_LIMIT(2)는 값은 확정되었으나 아직 구현되지 않은 정책이다.
  - 근거: policy.js에 정의만 있고 사용처가 없다.

## 검토 시 주의
- 같은 24라도 의미가 다르다: 취소 마감(policy.js), 로그인 유지(session.js), 관리자 최근 통계(report.js), 리마인드(schedule.js).
- BookingDetail.js는 `hoursLeft - 24`로 24를 직접 적어 두어 policy.js와 연동되지 않는다.
- 문구에도 "24시간"이 직접 적혀 있다(ko.json, 약관, SMS, 메일). 값 변경 시 같이 고쳐야 한다.

## 결정 필요 / 미확인
- 리마인드 발송 시점(전날 같은 시각)을 취소 마감 변경과 함께 조정할지: 결정 필요
- terms.md 제6조 2항 "예약 수는 회사가 정한다"와 MAX_ACTIVE_BOOKINGS 값 3의 관계: 미확인
- 노쇼 2회 도달 시 제한 방식과 기간(약관 제7조 3항에는 "제한될 수 있다"만 있음): 결정 필요
