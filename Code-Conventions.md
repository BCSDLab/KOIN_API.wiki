# Java 코드 컨벤션

동아리 내에서 자체적으로 자바 코드 컨벤션을 만들었다. 이에 대해 소개한다.

## 참고

해당 컨벤션은

- [캠퍼스 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/#_intellij)
- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)

을 참고하여 작성되었다.

네이버 캠퍼스 핵데이 컨벤션을 기조로 하여, 디테일이 부족한 부분들은 구글 스타일을 참고하였다.

## 커스텀 설정

자체적으로 커스텀한 부분들에 대해 설명하겠다.

### `static import`

static import는 와일드카드(`*`) 사용을 허용한다. 단, 3개부터 허용한다.

- intellij formatter 설정: `<option name="NAMES_COUNT_TO_USE_IMPORT_ON_DEMAND" value="3" />`

### 줄 최대 너비

네이버는 120, 구글은 100자 기준으로 줄 최대 너비를 잡으나,
우리는 80개를 기준으로 한다.

### 빈 줄

- 메서드 사이에 빈 줄을 추가한다.
  - 클래스의 마지막 메서드에는 빈 줄을 추가하지 않는다. (메서드를 포함하여 클래스 내부의 마지막 괄호에 빈 줄을 추가하지 않는다.)
- 첫 번째 필드 선언 이전, 빈 줄을 추가하는 것은 자유다.

  ```
  public class Keys {
    private static class Identities0 {
      public static Identity<Long> IDENTITY_BILLING_OFFERINGS1 = Internal.create();
      public static Identity<Long> IDENTITY_BILLING_OFFERINGS2 = Internal.create();
    }
  }
  ```

  or

  ```
  public class Keys {

    private static class Identities0 {

      public static Identity<Long> IDENTITY_BILLING_OFFERINGS1 = Internal.create();
      public static Identity<Long> IDENTITY_BILLING_OFFERINGS2 = Internal.create();
    }
  }
  ```

  을 모두 허용한다.

  - 참고: [구글 컨벤션의 관련 이슈](https://github.com/google/google-java-format/issues/476)

## 설정 적용

적용 가능한 설정 방법들에 대해 알아보자.

### `IntelliJ Formatter(code styles)`

![](https://velog.velcdn.com/images/invidam/post/f95105b8-f998-4112-9444-19f67feb66eb/image.png)

인텔리제이에서 코드를 작성할 때, 적용되는 코드 스타일 **설정**이다. 인텔리제이의 `Setting` -> `Editor` -> `Code style`에서 설정할 수 있다. `.editorconfig` 파일로 내보낼 수도 있다.

참고: [Code style and formatting | IntelliJ IDEA](https://www.jetbrains.com/help/idea/code-style.html)

### `.editorconfig`

![](https://velog.velcdn.com/images/invidam/post/778cf4b1-0447-4fbc-b740-acfa65ffb094/image.png)

인텔리제이를 떠나 여러 IDE에서 활용가능한 컨벤션 **파일**이다.
루트 경로에 해당 파일을 넣으면 (코드 작성시) 적용이 되기에 깃을 이용하여 공유하면 유용하다. 인텔리제이 코드 스타일과 비교하였을 때, 세부적인 설정(src, test에 따른 구분) 등에 사용할 수 있다고 한다.

참고

- [EditorConfig](https://editorconfig.org/)
- [EditorConfig | IntelliJ IDEA](https://www.jetbrains.com/help/idea/editorconfig.html)

### `Check-style`

![](https://velog.velcdn.com/images/invidam/post/010067dc-1744-4235-99da-88580226b6ea/image.png)

정적 코드 분석 도구(**플러그인**)이다. 실행시키면 해당 컨벤션이 맞게 적용이 됐는지 아닌지를 알려준다.

참고

- [checkstyle – Checkstyle 10.12.4](https://checkstyle.sourceforge.io/)
- [CheckStyle-IDEA - IntelliJ IDEs Plugin | Marketplace](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea)

### 적용

[캠퍼스 핵데이 Java 코딩 컨벤션 - 부록](https://naver.github.io/hackday-conventions-java/#editorconfig)
부터 참고하자. IntelliJ Foramtter, `.editorconfig`, Check-Style은 물론 maven, gradle의 빌드도구에 적용하는 방법까지 나와있다.

(사용중인 프로젝트에서는 지금 당장 전 범위의 코드들까지는 적용할 계획이 없어 빌드 도구와 함께 사용하진 않았다.)