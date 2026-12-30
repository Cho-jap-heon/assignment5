# 컴퓨터구조 과제 5: PWM 밝기 조절 프로그램

메모리 맵 I/O로 PWM을 제어하는 MIPS 프로그램의 기계어(`memfile.dat`)다. CPU 코드는 들어 있지 않다.

## 동작

1. 주소 `0x9C`에 1을 써서 PWM을 켠다.
2. 주소 `0x98`의 듀티 값을 0에서 64까지 1씩 올린다.
3. 다시 64에서 0까지 1씩 내린다.
4. 2번으로 돌아가 반복한다.

값을 한 번 바꿀 때마다 짧은 지연 반복문을 돈다.

같은 주소를 쓰는 CPU와 PWM 회로는 [CA_PBL_MIPS_PWM](https://github.com/Cho-jap-heon/CA_PBL_MIPS_PWM)에 있다.
