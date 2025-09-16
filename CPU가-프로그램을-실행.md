# CPU란?
```
중앙처리장치(CPU)는 소프트웨어로부터 받은 명령어를 실행하는 장치로, 연산을 수행하는 연산장치(ALU)와 연산을 제어하는 제어장치(Control Unit)로 이루어져 있습니다. 
마이크로프로세서라고도 불리며, 대표적인 제조사는 인텔과 AMD입니다.  
또한 CPU(Central Processing Unit)는 컴퓨터의 핵심 처리 장치로, 프로그램을 이루는 명령어들을 순차적으로 실행하여 원하는 작업을 수행합니다. 
명령어 실행 과정은 일반적으로 **페치(Fetch) → 디코드(Decode) → 실행(Execute) → 저장(Store/Write-back)**의 사이클로 설명됩니다.
```

<img width="500" height="500" alt="1757935968891" src="https://github.com/user-attachments/assets/42bc3ef4-f059-4539-8294-8762094f8511" />

```
* 프로그램 카운터: 다음에 수행할 메모리 주소를 가지고 있습니다.
* 메모리 주소 레지스터: 프로그램 카운터에서 수행할 주소를 넘겨받은 다음에 그 주소를 찾아가 데이터를 가져옵니다.
* 메모리 버퍼 레지스터: 메모리 주소 레지스터가 가져온 데이터나 명령어를 일시적으로 저장합니다. 

* 명령어 레지스터: 명령어 사용될 레지스터로 명령어에 관한 데이터를 저장합니다.

* 누산기 레지스터:연산과 관련된 데이터로 연산의 결과 값이나 중간 값을 일시적으로 저장합니다. 
  그리고 최종결과는 메모리 버퍼 레지스터를 통해 메모리로 전송됩니다. 

* 제어장치: 명령어 레지스터에 있는 명령어를 받은 다음에 해석하고 시스템에 지시를 합니다.

* ALU는 산술, 논리를 연산합니다.
```

```

## CPU 구조와 원리 
### 거의 모든 종류의 CPU가 하는 일은 요약해보면 대부분 4개 기능이 있습니다.
* Fetch(인출) : 메모리상의 프로그램 카운터가 가리키는 명령어를 CPU로 인출하여 적재입니다.
* Decode(해석) : 명령어의 해석. 이 단계에서 명령어의 종류와 타겟 등을 판단합니다. 
* Execute(실행) : 해석된 명령어에 따라 데이터에 대한 연산을 수행합니다. 
* Store / Writeback(쓰기) : 명령어대로 처리 완료된 데이터를 메모리에 기록합니다.
```

## CPU 작동 원리

C언어나 파이썬같은 고급언어로 작성된 프로그램은 컴파일러를 통해 어셈블리어로 변환되고 어셈블리어는 어셈블러를 통해 기계어로 변환됩니다.

위와 같은 과정을 간단히 C = A + B로 표현해보겠습니다.

변환되는 과정
C = A + B는 컴파일러를 통해 LOAD [10], ADD [11], STORE [12]로 변환되고 어셈블러를 통해 각각 기계어로 변환됩니다.

두줄에 걸쳐 저장된 명령어들
어셈블리어 명령어 하나당 16비트의 기계어로 변환되는데 RAM은 8비트씩 저장하므로 두줄에 걸쳐 저장됩니다.

###  CPU가 어떻게 처리하는 과정

#### Fetch(인출):

<img width="330" height="330" alt="ScreenShot Tool -20250915213317" src="https://github.com/user-attachments/assets/50a94bd5-ad84-4683-9354-7fe35ce0a055" />

 첫번째 프로그램 카운터에 가져와야 될 메모리 주소가 있습니다
 
<img width="330" height="330" alt="ScreenShot Tool -20250915222420" src="https://github.com/user-attachments/assets/02b53fde-ee28-414b-9b13-683798748779" />

두번째 이 주소는 메모리 주소 레지스터로 전달됩니다 그리고 메모리 주소 레지스터는 100번지에 있는 데이터를 가져옵니다


<img width="330" height="330" alt="ScreenShot Tool -20250915223032" src="https://github.com/user-attachments/assets/0a3f3681-f5a2-4106-b8a0-8c648eac8959" />

세번째 메모리 버퍼 레지스터에 저장하여 이렇게 메모리 데이터를 CPU를 가져오는 과정을 인출이라고 합니다

#### Decode(해석): 

<img width="330" height="330" alt="ScreenShot Tool -20250915221702" src="https://github.com/user-attachments/assets/acd44607-0659-4fa9-8bea-3b3106d6785d" />

이 정보는 메모리 10번지에 있는 데이터 가져오라는 명령이기 때문에 명령 레지스터로 이동합니다

<img width="330" height="330" alt="ScreenShot Tool -20250916180129" src="https://github.com/user-attachments/assets/bc8a7d22-45de-4cca-a6ab-b87f9b107f0a" />

그리고 프로그램 카운터에 2가 더해집니다.

사진출처 
CPU는 어떻게 작동할까? https://www.youtube.com/watch?v=Fg00LN30Ezg
