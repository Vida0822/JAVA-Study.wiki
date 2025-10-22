<br> 

# 1. 환경 변수 설정 
* 어느 위치에서든 java, javac 명령어 사용하기 위해서는 OS에 환경 변수를 설정해주어야함 
> [설정]-[시스템 속성]-[환경변수]-[시스템변수설정] 

### 1) 변수 추가: JAVA_HOME 
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/f82b4a37-de5d-4326-bcbd-6f69557a11c7" />
<br> 

### 2) Path 등록 
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/3e304cec-d7b1-4d96-9178-c7f9d6d4861a" />
<br> 

### 3) CMD 에서 확인 
> ※ 터미널 재실행해야 설정 변경 반영됨!!! 
<img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/e8a8209a-cd46-4c41-8ad4-01a34cb39eae" />

<br>
<br> 


# 2. Compile 
> **꼭 패키지 경로 직전까지 이동된 경로에서 실행해야함**
```bash 
PS C:\SCSA_JAVA\SW\myJAVA\first> javac -d bin src\DataType.java
```
* PS C:\SCSA_JAVA\SW\myJAVA\first : 컴파일 명령 위치 -> 프로젝트 루트 폴더 
* javac : 컴파일 명령어 
* -d bin : 컴파일된 .class 파일을 저장할 디렉토리 -> bin 폴더 
* src\DataType.java : 컴파일할 Java 소스 파일 경로 

<br>
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/bd988f33-a99b-4f3b-9358-4a1f404844d3" />

<br>
<br> 


# 3. Run
> **꼭 패키지 경로 직전까지 이동된 경로에서 실행해야함**
```bash
PS C:\SCSA_JAVA\SW\myJAVA\first> java -cp bin First
```
* PS C:\SCSA_JAVA\SW\myJAVA\first : 실행 명령 위치 -> 프로젝트 루트 폴더 
* java : java 파일 실행 명령어 
* -cp bin = -classpath bin  -> 클래스 파일(.class)이 들어 있는 디렉토리(bin)를 지정 
* First : 실행시킬 클래스 파일 

<img width="500" height="30" alt="image" src="https://github.com/user-attachments/assets/96600b70-3ead-4f7b-8d8b-109eb77039e9" />

<br>
<br> 

### * 기타 
- java의 패키지는 OS의 디렉토리 개념과는 다르기 때문에 터미널 명령어를 패키지 내에서 실행 시 오류 발생할 수 있음 
-> 왠만하면 패키지 루트 경로에서 실행 (src, bin 위)  
 