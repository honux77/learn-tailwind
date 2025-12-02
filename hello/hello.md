# 🎨 Tailwind CSS 필수 유틸리티 정리 (Markdown)

## 1. 색상 (Colors)
bg-{color}-{value}
text-{color}-{value}
border-{color}-{value}


예시:

```
bg-blue-500
text-gray-700
border-red-300
```

## 2. 여백 (Spacing)

Margin
m-4      // 전체 마진
mt-2     // 위쪽
mb-6     // 아래쪽
mx-4     // 좌우
my-2     // 상하

Padding
p-4
px-2     // 좌우
py-1     // 상하
pt-4     // 위

## 3. 글자 (Typography)

크기
text-xs
text-sm
text-base
text-lg
text-xl
text-2xl
text-3xl

굵기
font-light
font-normal
font-semibold
font-bold

줄 간격
leading-none
leading-tight
leading-normal
leading-relaxed
leading-loose

정렬
text-left
text-center
text-right

4. 박스 스타일 (Borders & Radius & Shadow)
Border
border
border-0
border-2
border-t  // top
border-b  // bottom

Border Radius
rounded
rounded-md
rounded-lg
rounded-xl
rounded-full

그림자
shadow
shadow-md
shadow-lg
shadow-xl
shadow-inner

5. 배경 (Backgrounds)
bg-white
bg-gray-100
bg-blue-500
bg-gradient-to-r
from-blue-500 to-purple-500

6. 레이아웃 (Display & Sizing)
Display
block
inline-block
inline
flex
grid
hidden

Width / Height
w-full
w-1/2
w-64
h-screen
h-10
min-h-full

7. Flexbox
컨테이너
flex
inline-flex
flex-col
items-center
items-start
items-end
justify-center
justify-between
gap-4

flex item
flex-1
flex-none
flex-grow
flex-shrink

8. Grid
기본 구조
grid
grid-cols-1
grid-cols-2
grid-cols-3
gap-2
gap-4


반응형 예시:

grid-cols-1 md:grid-cols-2 lg:grid-cols-4

9. 간격 제어 (Gap)
gap-1
gap-2
gap-4
gap-8


Flex와 Grid 모두에서 작동합니다.

10. Position (위치)
relative
absolute
fixed
top-0
right-0
bottom-0
left-0
z-10
z-50

11. 반응형 (Responsive Prefixes)
sm:
md:
lg:
xl:
2xl:


예:

text-sm md:text-base lg:text-xl
flex-col md:flex-row

12. 상태 클래스 (State Variants)
Hover
hover:bg-blue-600
hover:text-white

Active
active:scale-95
active:bg-gray-300

Focus
focus:outline-none
focus:ring
focus:ring-2

Disabled
disabled:opacity-50
disabled:cursor-not-allowed

13. Transition / Animation
transition
transition-colors
transition-all
duration-150
duration-300
ease-in
ease-out


버튼 적용 예시:

hover:bg-blue-600 active:scale-95 transition duration-200

## 📌 요약: Tailwind 핵심 13개 카테고리

Colors

Spacing

Typography

Border

Radius

Shadow

Background

Display/Layout

Flex

Grid

Position

Responsive

States & Transition