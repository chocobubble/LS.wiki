<br>

> 언리얼 엔진으로 제작한 개인 프로젝트의 위키입니다.

<br>

# 게임 소개

 
- 게임 장르 : looter shooter(TPS + RPG)
- 제작 인원 : 1인 (개인 프로젝트)
- 사용 엔진 및 언어 : 언리얼 엔진 v5.2, c++

---

<br>

# 플레이 영상
[![play](https://img.youtube.com/vi/greOcRCExUE/0.jpg)](https://youtu.be/greOcRCExUE)

---

<br>


# 게임 로직 설명

### [Document](https://github.com/chocobubble/LooterShooter/wiki/Document)


---

<br>

# 프로젝트 소스 코드

### [LooterShooter](https://github.com/chocobubble/LooterShooter/tree/main/Source/LooterShooter)

---

<br>

# 프로젝트 목표

> 코딩 표준, 유지보수를 위한 코드의 유연성, 게임 성능을 위한 최적화에 중점을 두고 개발했습니다.

<br>

## 코딩 표준

[[코딩 표준](https://docs.unrealengine.com/5.2/ko/epic-cplusplus-coding-standard-for-unreal-engine/)]

- 코드를 공유했을 때 다른 개발자가 빠르고 쉽게 이해할 수 있도록 에픽의 코딩 표준을 따랐습니다.

### 명명 규칙

- 변수, 메서드, 클래스들의 이름을 주석 없이 내용 파악을 할 수 있도록 명확하게 명명했습니다.
- 이름의 각 단어의 첫 글자를 대문자로 하고, 단어 사이에 언더스코어를 사용하지 않았습니다.
- 타입 이름에 접두사를 포함하여 변수명과 구분할 수 있게 했습니다.

<br>

## 유연성(확장성)

> 제작 중 기획 변경에 대비하여, 유연한 코드 작성을 통해 쉽게 수정이 가능하도록 했습니다.

### 데이터 시스템

- csv와 UDataTable을 활용하여 무기, 캐릭터의 스탯과 에셋 등을 설정했습니다.
- C++ 코드에 의존적이지 않고 빌드 없이 데이터 등을 수정할 수 있게 코딩했습니다.
- 총 반동 또한 curve를 이용해 별도의 수식 코딩 없이 쉽게 변경 가능하게 했습니다.


### 컴포넌트 패턴

- 캐릭터의 각 기능을 컴포넌트로 분리해 각 기능을 디커플링하고, 클래스의 크기를 줄여 향후 기능 추가나 수정사항을 쉽게 반영할 수 있도록 했습니다.
- Player의 Equipment, Inventory, Defense, Resource 등의 기능을 컴포넌트로 분리해 부착했으며, 몬스터 구현 시에도 이 컴포넌트를 재활용하여 부착했습니다.



### 상속과 다형성

- 장비 아이템의 부가 속성을 구현하기 위해 다형성을 이용하였습니다. 각 부가 속성들은 UWeaponAbility 를 상속한 자식 클래스로 구현하였고, 능력치 적용 가상 함수를 두었습니다.
- 장비 아이템의 AbilityComponent가 아이템에 부착된 속성들을 TArray<UWeaponAbility > 컨테이너로 관리하며, 부가 속성 능력치 적용 시에는 TArray의 원소들의 능력치 적용 가상함수를 호출하게 했습니다.

<!--
- 레벨에 따른 다양한 스탯을 코드로 단순 구현하지 않고, csv를 활용
-->


### 적은 연관성

- 클래스간 연관성이 높으면 코드 유지보수가 어려우므로 연관성을 낮추는 것을 목표로 코드를 작성했습니다.
- 그러기 위해 각 기능마다 UML Diagram을 만들어 클래스간 의존 관계를 파악하였고, 상호 연관 등을 없애는 방향으로 설계하였습니다.

<br>

## 가독성

- 변수, 함수, 클래스의 이름만 보고 역할을 바로 알 수 있도록 네이밍 했습니다.
- 부족하다고 판단되는 경우는 주석을 달아 이해를 도울 수 있게 했습니다.
- 함수나 클래스 안의 코드가 길어지는 경우에는 기능별로 세분화하였습니다.



<br>

## 무결성

- 잘못된 메모리 접근을 막기 위해 포인터가 nullptr 인지 체크하고, 배열의 경우에는 범위를 벗어나지 않았는 지 먼저 체크하고 사용할 수 있도록 했습니다.

---


<br>

# 최적화

## AActor vs UObject

- 인벤토리 내 아이템 같은 객체들은 씬에 표현될 필요가 없으므로 최적화를 위해 AActor 아닌 UObject로 구현했습니다. 아이템을 장착하는 경우에는 AActor 객체로 인스턴스화 하도록 구현했습니다.


<br><br><br><br>


<!--
# 게임 목표

- TPS 방식으로 플레이하며 캐릭터를 육성해 나갑니다.
- 레벨이 증가함에 따라 잠금 되었던 스킬들이 하나씩 해제됩니다.
- 레벨이 증가함에 따라 드랍되는 장비들의 아이템 레벨들이 올라가며, 장비들의 능력치 또한 상승합니다

- <예시 코드> - ability 문서에 적자..

```cpp
UCLASS()
class UWeaponAbility : public UObject
{
	GENERATED_BODY()
public:
	virtual void ApplyAbility(ULSWeaponDefinition* WeaponDefinition) {}
	virtual void SetAbilityStat(float Stat);
protected:
	UPROPERTY()
	float AbilityStat;
};

UCLASS()
class UBulletDamageAbility : public UWeaponAbility
{
	GENERATED_BODY()
public:
	virtual void ApplyAbility(ULSWeaponDefinition* WeaponDefinition) override;
};

UCLASS( ClassGroup=(Custom), meta=(BlueprintSpawnableComponent) )
class LOOTERSHOOTER_API ULSWeaponAbilityComponent : public UActorComponent
{
	GENERATED_BODY()
private:
	UPROPERTY()
	TArray<UWeaponAbility*> AbilityList;
public:	
	void EnhanceWeaponStat(ULSWeaponDefinition* WeaponDefinition);		
};

void UWeaponAbility::SetAbilityStat(float Stat)
{
	AbilityStat = Stat;
}

void UBulletDamageAbility::ApplyAbility(ULSWeaponDefinition* WeaponDefinition) 
{
	WeaponDefinition->SetBulletDamage(WeaponDefinition->GetBulletDamage() + WeaponDefinition->GetBulletDamage() * AbilityStat);
}

void ULSWeaponAbilityComponent::EnhanceWeaponStat(ULSWeaponDefinition* WeaponDefinition)
{
	for(UWeaponAbility* Ability : AbilityList)
	{
		Ability->ApplyAbility(WeaponDefinition);
	}
}
```

-->