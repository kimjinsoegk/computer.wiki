# CPU란?
CPU(Central Processing Unit, 중앙 처리 장치)는 컴퓨터의 '뇌'에 해당하는 핵심 부품으로, 
사용자의 지시를 해석하고 프로그램의 명령어를 처리하며, 산술·논리 연산을 수행하고 
다른 하드웨어 장치를 제어합니다.

---

## 컴퓨터의 기억 장치
저장 장치는 속도와 용량, 가격에서 차이가 있습니다.  
오른쪽으로 갈수록 속도는 빨라지지만 용량은 줄고 가격은 비싸집니다.

**HDD → SSD → RAM → CACHE → REGISTER**

### 하드디스크(HDD/SSD)
대용량 저장 장치로, 전원이 꺼져도 데이터가 유지됩니다.

### RAM (Random Access Memory)
실행 중인 프로그램과 데이터를 임시로 저장하는 휘발성 메모리입니다.

### CACHE 메모리
CPU 내부 또는 가까이에 위치한 고속 메모리로, 자주 사용하는 데이터를 저장하여 
처리 속도를 높입니다.

- **L1**: 가장 빠르지만 용량이 작음 
 
- **L2**: L1보다 느리지만 용량이 큼  

- **L3**: 가장 느리지만 용량이 가장 큼  

CPU는 L1 → L2 → L3 순으로 데이터를 찾고, 없으면 RAM에서 읽습니다.

---

## CPU 내부의 REGISTER와 구성 요소
레지스터(Register)는 CPU 내부에서 데이터를 일시적으로 저장하는 가장 빠른 메모리입니다.

- **프로그램 카운터(PC)**: 다음에 실행할 명령어의 메모리 주소 저장

- **메모리 주소 레지스터(MAR)**: 프로그램 카운터(PC)나 제어장치 등이 전달한 수행할 주소를 저장한 후, 그 주소를 찾아가 데이터를 메모리 버퍼 레지스터(MBR)에게 전달.

- **메모리 버퍼 레지스터(MBR)**: 메모리 주소 레지스터(MAR)가 가져온 데이터나 명령들을 일시적으로 저장한다. 저장된 데이터가 명령어이면, 명령어 REGISTER로, 연산에 사용될 데이터는 누산기 REGISTER로 이동한다.

- **명령어 레지스터(IR)**: 현재 실행 중인 명령어 저장

- **누산기(ACC)**: 연산의 중간 결과나 최종 결과 저장

### 제어 장치(Control Unit)
명령어를 해석하고 각 부품에 제어 신호를 보냄.

### ALU (Arithmetic Logic Unit)
산술 연산과 논리 연산을 수행함.

# CPU의 작동 원리 예시 (Fetch(인출) → Decode(해석) → 실행 → 저장)

고급언어(사용자가 사용하는 언어 ex) C언어,Python 등.) ---(컴파일러)---> 어셈블리어(CUP가 실행할 수 있는 언어) ---어셈블러---> 0과1인 기계

<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/6736b848-5044-4705-ac43-7bf720b663c8" />

1. 왼쪽에 있는 사진은 A와B의 값을 더해 C에 저장한다는 고급언어이다.
2. 중간에 있는 사진은 고급언어를 컴파일 과정을 거치면 LOAD ADD STORE과 같은 어셈블리어 나타낼 수 있다.
3. 오른쪽에 있는 사진은 어셈블리어는 정해진 규칙에 따라 기계어로 변환된 상태입니다. 기계어의 앞 6자리는 0,1로 이루어진 6비트로 이루어졌으며, 뒤에 오는 값은 데이터이며, 10비트로 이루어져있습니다. 이렇게 되면 1줄에 16비트로 이루어진 16비트 언어이며, 프로세서가 한 번에 처리할 수 있는 값이 16비트이다.

+ 컴파일러 1 -> 2
+ 어셈블리어 2 -> 3

+소프트웨어는 명령어와 데이터의 집합체이다.

## Fetch(인출)
<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/4a3c9a5a-4f90-4782-91db-6b25dfd80883" />

인출과정
1. PC에 가져와야 할 메모리 주소가 있다.
2. PC에 있던 주소가 MAR에게 전달된다.
3. MAR은 주소에 있는 값을 가져와 MBR에 저장한다.

## Decode(해석)
<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/cc2b7778-8852-46af-b3d2-bcf561a721a2" />

해석과정
LOAD[10] 시작
1. MBR에 있는 정보는 10번지에 있는 데이터를 가져오라는 "명령어"이기 때문에 IR으로 이동한다.
2. 다음에 수행 할 메모리는 전 주소보다 두 칸 아래에 있기 때문에 PC에 2가 더해진다. (32비트 프로세서는 4칸을 한번에 처리 가능하기에 4가 더해짐.)
3. IR에 저장된 명령은 제어장치(CU)로 이동되어 "해석"된다.
## 실행
<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/50936a9b-cccd-43d2-a00f-b63c47e7caa2" />

실행과정
1. 제어장치(CU)의 명령으로 MAR에 10이 입력되고, MAR은 10번지 데이터의 값을 읽어 와 MBR에 저장한다.
2. 10번지에 입력된 값은 명령어가 아닌, 데이터기 때문에 ACC에 저장된다.
LOAD[10] 끝
ADD[11] 시작
<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/484a18e8-e62e-4445-b4b9-787b20107407" />

3. PC에 있던 주소가 MAR에게 전달된다.
4. MAR에 다음 주소가 들어오고, 주소의 정보가 MBR에 들어다.
5. 11번지 주소 값을 더하라는 명령이기 때문에 IR로 이동.
6. PC에 다시 2가 더해짐.
7. 명령어는 제어장치(CU)로 이동되어 해석됨.
8. 더하기 명령어를 수행하기 위해, 누산기에 저장되었던 값이 ALU로 전달.

<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/dd0777d5-3f77-4221-9136-7ae21dfc513e" />

9. MAR에 11번지 주소가 입력되고, 11번지 데이터를 MBR에 저장.
10. MBR에 저장된 값은 데이터 이기에, ACC에 입력.
11. 값은 ALU에서 처리되고, 결과 값은 다시 ACC에 저장됨.
ADD[11] 끝
STORE[12] 시작
+이 모든 과정은 제어장치에 의해 컨트롤 된다.
## 저장
<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/5f32becc-b37b-4989-8e03-d15224aec3bf" />

1. PC에 있던 주소가 MAR에게 전달된다.
2. MAR에 다음 주소가 들어오고, 주소의 정보가 MBR에 들어간다.
3. MBR에 들어온 데이터는 "명령어" 이기에 IR로 이동한다.
4. PC에 2가 더해진다.

<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/aa99c2be-41eb-48f5-b8fb-37e68c6288b2" />

5. 저장하라는 명령어가 제어장치에서 해석되고, 12번지 메모리에 계산된 값을 저장하기 위해 MAR에 12를 저장한다.
6. ACC에 저장된 값은 MBR를 통해 12번지 메모리에 저장되며, 프로그램이 완료됨.

STORE[12] 끝