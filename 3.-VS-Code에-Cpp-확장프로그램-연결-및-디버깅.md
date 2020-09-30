# C/C++ Extension

[1. 설치 프로그램 및 셋업](https://github.com/zizaksa/study/wiki/1.-%EC%84%A4%EC%B9%98-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EB%B0%8F-%EC%85%8B%EC%97%85)

여기에서 VS Code와 C/C++ 확장 프로그램을 설치하였습니다. GCC라는 컴파일러도 역시 설치하였는데, 사실 GCC만 있어도 코딩하는데는 문제가 되지 않습니다. 하지만 디버깅 등의 작업이 필요할 경우, VS Code 자체에서는 지원하지 않고 확장프로그램을 설치해야 이용할 수 있습니다.

# 플러그인 셋업
먼저 작업폴더를 만듭니다. 여기서 폴더명을 **cpp-prac**이라고 지정하겠습니다. 폴더를 생성하고 VS Code로 해당 폴더를 엽니다. 폴더 열기는 `Open Folder...`를 클릭해서 열 수 있습니다.

폴더를 선택하면 빈 VS Code 화면이 뜹니다. **Ctrl+Shift+P**를 입력하고 화면에서 **C/C++: Edit Configurations (JSON)** 을 검색하여 클릭합니다.

![](https://raw.githubusercontent.com/zizaksa/study/master/wiki/img/3/select-extension.png)

클릭하면 아래 그림처럼 C/C++ 설정파일이 생성됩니다. 이 파일은 그대로 둡니다.

![](https://raw.githubusercontent.com/zizaksa/study/master/wiki/img/3/new-configuration.png)

# 디버깅
이제 VS Code에서 디버깅을 할 수 있습니다. 디버깅을 위해 테스트 할 코드를 생성합니다. 파일명은 **debug-test.cpp**로 하고 파일을 하나 만듭니다. 코드는 아래와 같이 작성합니다.

```cpp
#include <stdio.h>

int main() {
    int sum = 0;

    for (int i = 0; i < 25; i++) { 
        sum += i;
    }

    sum ^= 374;

    printf("Sum XOR 374 = %d\n", sum);
    return 0;
}
```
코드를 다 작성했다면 **F5**키를 누릅니다. 그러면 **Select Environment**가 나올텐데, 여기서 **C++(GDB/LLDB)** 를 선택합니다.

![](https://raw.githubusercontent.com/zizaksa/study/master/wiki/img/3/begin-debug.png)

그런 뒤 다음 항목에서 **g++ - 활성 파일 빌드 및 디버그**를 선택합니다. 그럼 이제 설정이 완료되었습니다.

![](https://raw.githubusercontent.com/zizaksa/study/master/wiki/img/3/begin-debug-2.png)

조금 기다리시고 하단에 **TERMINAL** 부분을 누르시면 아래 화면과 같이 정상적으로 작동하는 것을 볼 수 있습니다.

![](https://raw.githubusercontent.com/zizaksa/study/master/wiki/img/3/success-exec.png)

이제 본격적인 디버깅을 위해 변수를 Watch 하는 방법을 알아봅시다.

가장 먼저 `printf()` 부분에 Break Point (BP)를 잡아야 합니다. BP란 코드를 실행할 때 더이상 진행하지 않고 여기서 코드 실행을 잠시 일시정지 시켜주는 역할을 합니다. BP를 잡는 방법은 디버깅할 코드의 줄 번호 왼쪽을 클릭하면 빨간색 점이 나타납니다. 그렇게 되면 BP가 잡히게 됩니다. 그런 다음 F5를 누르면 BP를 잡은 코드에 하이라이팅 되면서 코드 진행이 멈추는 것을 볼 수 있습니다.

![](https://raw.githubusercontent.com/zizaksa/study/master/wiki/img/3/success-debug.png)

왼쪽의 벌레 아이콘을 클릭하면 **WATCH** 부분이 있습니다. 여기에 마우스를 올리면 **+** 아이콘이 나타나고 버튼을 누르면 **Expression to watch**라며 하나 나타납니다. 그 곳에 `sum ^ 374`를 입력하고 300이 나오는지 확인합니다.

# 마치며
코드를 짜다가 디버깅이 필요할 때가 많습니다. 위에서 설명한 것은 가장 기초적인 부분이므로 원하는 방식으로 수정해서 할 수 있습니다. 구글에다가 **VS Code C++ Debugging** 이라고 쳐도 많은 문서가 나오고, 디버깅 설정을 위해 **c_cpp_properties.json**을 수정하라고 할 것입니다. 이 파일은 위에서 보다시피 가장 첫 설정을 하면 나오는 **.vscode** 폴더에 들어가있습니다. 이 파일을 열어서 수정하시어 디버깅 설정을 바꿀 수 있습니다.