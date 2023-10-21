<br>

> 언리얼 엔진으로 제작한 개인 프로젝트의 위키입니다.

<br>

# 게임 소개

 
- 게임 장르 : looter shooter(TPS + RPG)
- 제작 인원 : 1인 (개인 프로젝트)
- 사용 엔진 및 언어 : 언리얼 엔진 v5.2, c++

---

# 플레이 영상
- 이미지 클릭 시 유튜브에서 영상 실행 가능합니다.

[![play](https://img.youtube.com/vi/greOcRCExUE/0.jpg)](https://youtu.be/greOcRCExUE)

---

<br>

# 주요 기능

## 1. 데이터 시스템
- C++ 코드에 의존적이지 않게 데이터들을 관리할 수 있게 데이터 시스템을 구축했습니다.
- 이를 통해 재빌드할 필요 없이 데이터 변경만으로 무기나 캐릭 스탯 등의 수치들을 조절할 수 있습니다.
- 이렇게 구축한 데이터 시스템을 이용하면 프로그래머의 도움 없이 데이터 추가, 변경등이 가능합니다.
- 데이터 시스템을 만드는 과정에서 데이터를 코드와 분리하여 관리하는 방법의 중요성을 알게 되었습니다.

### [[데이터 시스템 코드 링크]](https://github.com/chocobubble/LS/wiki/%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%8B%9C%EC%8A%A4%ED%85%9C)

<br>

---

## 2. 컴포넌트 기반의 설계
- 게임을 개발하다 보면, 여러 기능을 구현하기 위해 특정 클래스의 양이 방대해지는 경우가 있었습니다.
  - 특히 RPG 게임 특성 상 캐릭터를 구현하는 클래스의 크기가 커져 수정 및 확장이 용이하지 않았습니다.
- 이런 문제를 해결하기 위해 컴포넌트 기반 설계를 도입했습니다.
  - Defense, Resource, Equipment, Inventory 등의 기능을 컴포넌트로 분리했으며,
  - 이를 몬스터 구현 등에 재사용했습니다.
- 그리고 컴포넌트 간의 의존성을 줄이기 위해 delegate를 이용했습니다.

### [[컴포넌트 코드 링크]](https://github.com/chocobubble/LS/wiki/%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8)

<br>

---

## 3. 다형성
- 무기의 부가 속성 구현 시 다형성을 활용하였습니다.
- 무기 클래스에 다양한 부가 속성을 구현하는 과정에서 무기 클래스가 과도하게 커지는 경향이 있었습니다.
- 그리고 부가 속성을 추가할 때 마다 무기 클래스를 수정해야 했고 그 과정속에서 에러가 발생하는 경우가 있었습니다.
- 해결 방안으로 다형성을 이용하여 유연하고 확장성있게 부가 속성을 구현했습니다.

### [[다형성 코드 링크]](https://github.com/chocobubble/LS/wiki/%EB%8B%A4%ED%98%95%EC%84%B1)

<br>

---


# 게임 로직 설명

### [[Document 링크]](https://github.com/chocobubble/LooterShooter/wiki/Document)


---

<br>

# 프로젝트 소스 코드

### [[코드 링크]](https://github.com/chocobubble/LooterShooter/tree/main/Source/LooterShooter)

---
