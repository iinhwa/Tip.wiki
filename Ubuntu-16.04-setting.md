1. 부팅디스트로 설치
2. 네트워크 연결
   System Setting -> Network -> Options -> IPv4 Settings
3. gpu 드라이버, CUDA, cudnn(8.0 깔지말고 9.0 깔기)
   https://jellysong.tistory.com/12
   import torch
   print(torch.cuda.get_device_name(0)) #잘 깔렸는지 확인
   (CUDA, Nvidia driver 버전: https://developer-thislee.tistory.com/14) ctrl+alt+f1
4. 한영키
   https://cupjoo.tistory.com/1
5. Ubuntu-Windows 폴더 공유
   https://gamdekong.tistory.com/65
   (비밀번호 설정: https://webnautes.tistory.com/490)
6. 새 하드 추가
   https://psychoria.tistory.com/521 https://m.blog.naver.com/kimmingul/220639741333, chmod 777-수정가능
*git: https://niceman.tistory.com/105

apt-get 오류 해결방법
https://blackcon.tistory.com/138

nvidia 드라이버 재설치
https://eee2.tistory.com/10

conda install pytorch==1.2.0 torchvision==0.4.0 cudatoolkit=9.2 -c pytorch
