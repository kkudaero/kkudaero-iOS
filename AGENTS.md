# AGENTS.md

kkudaero-ios에서 작업하는 코딩 에이전트가 따라야 하는 규칙입니다. 어떤 에이전트를 쓰더라도 같은 모양의 코드가 나오게 하는 것이 목적입니다.

꾸대로는 일본 구매대행을 처음 시작하는 1인 사업자를 돕는 서비스입니다. 이 앱은 웹의 **보조 도구**로, 통관 상태 알림 확인, 송장 입력, 빠른 계산처럼 이동 중에 하는 일을 맡습니다. 데이터와 계산은 모두 `kkudaero-server`가 맡습니다.

## 1. 프로젝트 정보

- SwiftUI 앱, 최소 iOS 17.0, Swift 5 언어 모드
- 구조: MVVM, 기능(Feature) 단위 폴더
- 라이브러리: Alamofire(통신)
- 기본 actor 격리가 `MainActor`입니다(`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`). View, ViewModel, Service에 `@MainActor`를 붙이거나 `DispatchQueue.main`, `MainActor.run`으로 감싸지 않습니다.
- Xcode 폴더 동기화 방식입니다. 파일을 폴더에 만들면 자동으로 타깃에 포함되므로 `project.pbxproj`를 수정하지 않습니다.
- `Config.xcconfig`는 git에서 제외된 파일이고 없으면 빌드가 실패합니다. 이 파일을 만들거나 커밋하지 않고, 없으면 사용자에게 알립니다. 필요한 키 이름은 `Config.example.xcconfig`에만 적습니다.
- 이 저장소는 나중에 **public**으로 공개합니다. 공개돼도 문제없는 코드만 커밋합니다.
- 웹에서 할 수 있는 일은 앱에서도 똑같이 할 필요가 없습니다. 앱만으로 서비스를 다 쓰게 만들지 않습니다(웹 우선).

## 2. 빌드 확인

작업을 끝냈다고 말하기 전에 아래 명령으로 빌드가 성공하는지 확인합니다.

```bash
xcodebuild -project Kkudaero/Kkudaero.xcodeproj -scheme Kkudaero -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

## 3. 폴더 구조

```
Kkudaero/Kkudaero/
├─ App/                      앱 진입점, RootView, AppDependency, AppRouter, Route, AppTab, AppSheet
├─ Core/
│  ├─ Network/               공통 네트워크 레이어 (BaseService, Endpoint, HeaderType 등)
│  ├─ DesignSystem/          색, 폰트, 두 기능 이상에서 쓰는 공통 컴포넌트
│  └─ Extension/             <타입>+.swift
├─ Feature/
│  └─ <기능>/
│     ├─ View/               <기능>View.swift
│     ├─ ViewModel/          <기능>ViewModel.swift
│     ├─ Model/              <기능>Model.swift
│     └─ Network/
│        ├─ <기능>Endpoint.swift
│        ├─ <기능>Service.swift
│        ├─ Mock<기능>Service.swift
│        ├─ <기능>Mapper.swift
│        └─ DTO/<이름>ResponseDTO.swift, <이름>RequestDTO.swift
└─ Resource/                 Assets.xcassets, Info.plist, 폰트
```

- 새 화면은 `Feature/<기능>` 폴더를 만들어 그 안에 작성합니다.
- 기능 이름은 서비스 용어를 그대로 씁니다: `Customs`(통관 조회·알림), `Calculator`(관부가세·마진 계산), `Order`(주문 추적·송장 입력), `Manual`(대응 매뉴얼), `Checklist`(시작 체크리스트).
- `Core/Network`의 공통 구조는 한 번 만든 뒤에는 기능 작업 중에 바꾸지 않습니다. 바꿔야 하면 사용자에게 먼저 알립니다.
- 폴더에 첫 파일을 넣을 때 그 폴더의 `.gitkeep`은 지웁니다.

## 4. 네이밍

타입 이름에는 **기능 이름과 역할을 모두** 적습니다. 역할이 빠진 이름(`Customs`, `CustomsStatus`)은 쓰지 않습니다.

| 종류 | 파일·타입 이름 | 예 |
|---|---|---|
| 화면 | `<기능>View` | `CustomsView` |
| 화면에서 분리한 View | `<기능><이름>View` | `CustomsStatusCardView` |
| ViewModel | `<기능>ViewModel` | `CustomsViewModel` |
| 화면의 대표 Model | `<기능>Model` | `CustomsModel` |
| 그 밖의 Model | `<기능><이름>Model` | `CustomsStatusModel` |
| Service | `<기능>ServiceProtocol`, `<기능>Service` | `CustomsServiceProtocol`, `CustomsService` |
| Mock Service | `Mock<기능>Service` | `MockCustomsService` |
| Endpoint | `<기능>Endpoint` | `CustomsEndpoint` |
| Mapper | `<기능>Mapper` | `CustomsMapper` |
| DTO | `<이름>ResponseDTO`, `<이름>RequestDTO` | `CustomsStatusResponseDTO`, `CalculateDutyRequestDTO` |

- 타입·파일·에셋은 UpperCamelCase, 함수·변수·enum case는 lowerCamelCase를 씁니다.
- 약어는 `ID`, `URL`, `DTO`, `USD`, `KRW`만 허용하고 대문자로 씁니다. (`orderID`, `imageURL`)
- Bool은 `is`, `has`, `can`, `should`로 시작합니다.
- API 함수 이름은 HTTP 메서드에 맞춥니다: GET `fetch~`, POST `post~`/`create~`, PUT·PATCH `update~`, DELETE `delete~`.
- 한 기능의 Model은 모두 `<기능>Model.swift` 한 파일에 둡니다.

## 5. 기준 구현

새 기능은 아래 모양을 따릅니다. 기능 이름 `Customs`와 필드는 예시입니다.

### DTO: `Feature/Customs/Network/DTO/CustomsStatusResponseDTO.swift`

DTO는 서버 OpenAPI 명세(`/v3/api-docs`)의 응답 스키마와 1:1로 맞춥니다.

```swift
struct CustomsStatusResponseDTO: Decodable {
    let trackingNumber: String
    let status: String
    let statusLabel: String
    let updatedAt: Date
}
```

### Endpoint: `Feature/Customs/Network/CustomsEndpoint.swift`

```swift
enum CustomsEndpoint {
    case fetchStatus(trackingNumber: String)
}

extension CustomsEndpoint: Endpoint {
    var path: String {
        switch self {
        case .fetchStatus(let trackingNumber):
            return "/api/v1/customs-statuses/\(trackingNumber)"
        }
    }

    var method: HTTPMethod {
        switch self {
        case .fetchStatus:
            return .get
        }
    }
}
```

### Model: `Feature/Customs/Model/CustomsModel.swift`

```swift
struct CustomsStatusModel: Identifiable {
    let id: String
    let statusLabel: String
    let isHeld: Bool
    let updatedAt: Date
}
```

### Mapper: `Feature/Customs/Network/CustomsMapper.swift`

```swift
enum CustomsMapper {
    static func map(_ dto: CustomsStatusResponseDTO) -> CustomsStatusModel {
        CustomsStatusModel(
            id: dto.trackingNumber,
            statusLabel: dto.statusLabel,
            isHeld: dto.status == "HELD",
            updatedAt: dto.updatedAt
        )
    }
}
```

### Service: `Feature/Customs/Network/CustomsService.swift`

```swift
protocol CustomsServiceProtocol {
    func fetchStatus(trackingNumber: String) async throws -> CustomsStatusModel
}

final class CustomsService {
    private let baseService: any BaseServiceProtocol

    init(baseService: any BaseServiceProtocol) {
        self.baseService = baseService
    }
}

extension CustomsService: CustomsServiceProtocol {
    func fetchStatus(trackingNumber: String) async throws -> CustomsStatusModel {
        let response: CustomsStatusResponseDTO = try await baseService.request(
            CustomsEndpoint.fetchStatus(trackingNumber: trackingNumber)
        )
        return CustomsMapper.map(response)
    }
}

extension AppDependency {
    var customsService: any CustomsServiceProtocol {
        switch mode {
        case .live:
            return CustomsService(baseService: baseService)
        case .mock:
            return MockCustomsService()
        }
    }
}
```

### Mock Service: `Feature/Customs/Network/MockCustomsService.swift`

```swift
struct MockCustomsService {}

extension MockCustomsService: CustomsServiceProtocol {
    func fetchStatus(trackingNumber: String) async throws -> CustomsStatusModel {
        CustomsStatusModel(
            id: trackingNumber,
            statusLabel: "통관 진행 중",
            isHeld: false,
            updatedAt: .now
        )
    }
}
```

### ViewModel: `Feature/Customs/ViewModel/CustomsViewModel.swift`

```swift
import Observation

@Observable
final class CustomsViewModel {
    private(set) var status: CustomsStatusModel?
    private(set) var hasFetched = false
    private(set) var hasFailed = false

    private let trackingNumber: String
    private let service: any CustomsServiceProtocol

    init(trackingNumber: String, service: any CustomsServiceProtocol) {
        self.trackingNumber = trackingNumber
        self.service = service
    }

    func fetchStatus() async {
        defer { hasFetched = true }

        do {
            status = try await service.fetchStatus(trackingNumber: trackingNumber)
            hasFailed = false
        } catch {
            hasFailed = true
        }
    }
}
```

### View: `Feature/Customs/View/CustomsView.swift`

```swift
import SwiftUI

struct CustomsView: View {
    @State private var viewModel: CustomsViewModel

    init(viewModel: CustomsViewModel) {
        _viewModel = State(initialValue: viewModel)
    }

    var body: some View {
        content
            .task {
                await viewModel.fetchStatus()
            }
    }

    @ViewBuilder
    private var content: some View {
        if !viewModel.hasFetched {
            SkeletonBox()
        } else if viewModel.hasFailed {
            RetryMessageView(message: "통관 정보를 불러오지 못했어요.") {
                Task { await viewModel.fetchStatus() }
            }
        } else if let status = viewModel.status {
            Text(status.statusLabel)
        }
    }
}
```

### 화면 등록과 이동: `App/Route.swift`, `App/RootView.swift`

화면을 새로 만들면 `Route`에 case를 추가하고, `RootView`의 `destinationView(for:)`에서 그 화면을 만듭니다. ViewModel은 여기서 `AppDependency`의 Service를 넣어 만듭니다. 탭의 첫 화면은 `Route`에 넣지 않고 `RootView`의 `tabContentView`에 둡니다.

```swift
enum Route: Hashable {
    case customs(trackingNumber: String)
}
```

```swift
@ViewBuilder
private func destinationView(for route: Route) -> some View {
    switch route {
    case .customs(let trackingNumber):
        CustomsView(
            viewModel: CustomsViewModel(
                trackingNumber: trackingNumber,
                service: dependency.customsService
            )
        )
    }
}
```

화면에서는 `AppRouter`로 이동합니다.

```swift
Button(order.trackingNumber) {
    router.push(.customs(trackingNumber: order.trackingNumber))
}
```

## 6. 계층별 규칙

### 데이터와 계산

- **관부가세·마진·150달러 목록통관 판정은 서버가 계산합니다.** 앱은 서버가 준 결과를 보여 주기만 합니다. 같은 계산을 앱에 다시 구현하지 않습니다.
- 계산 결과는 화면에서 항상 **"예상"** 값으로 표시합니다.
- 체크리스트, 대응 매뉴얼, 고객 안내 문구는 앱에 직접 쓰지 않고 서버 API로 받아 옵니다.
- 서버가 주는 시각은 UTC입니다. 화면에 보여 줄 때 한국 시간으로 바꿉니다.

### 보안

- API 키, 토큰, 시크릿을 앱 코드나 `Info.plist`에 넣지 않습니다. 앱에 둘 수 있는 건 서버 주소처럼 공개돼도 되는 값뿐입니다.
- 관세청·네이버 등 외부 API는 앱에서 직접 부르지 않습니다. 모두 `kkudaero-server`를 거칩니다.
- 로그인 토큰은 Keychain에 저장합니다. `UserDefaults`에 저장하지 않습니다.
- 개인통관고유부호, 주소, 전화번호는 화면에 보여 줄 때 일부를 가리고, 로그(`print`)에 남기지 않습니다.
- 외부 로그인·인증 화면이 필요하면 `ASWebAuthenticationSession`을 씁니다. `WKWebView`로 로그인 화면을 띄우지 않습니다.

### 의존성 주입

- **`BaseService.shared`를 직접 쓰지 않습니다.** 앱 루트에서 `AppDependency`를 만들 때 한 번만 넣고, 그 밖의 코드는 모두 프로토콜(`any BaseServiceProtocol`, `any <기능>ServiceProtocol`)로 주입받습니다.
- Service와 ViewModel의 `init`에 기본값을 주지 않습니다. (`= BaseService.shared`, `= CustomsService()` 금지)
- 실제 구현과 Mock 중 무엇을 쓸지는 앱 루트의 `AppDependency(mode:)` 한 곳에서 정합니다.
- 기능마다 `<기능>Service.swift` 맨 아래에 `extension AppDependency`를 두고, `mode`에 따라 실제 Service나 Mock Service를 돌려줍니다. `App/AppDependency.swift`는 수정하지 않습니다.
- ViewModel은 `RootView`에서 `AppDependency`의 Service를 넣어 만듭니다. 기능 화면은 `AppDependency`를 직접 꺼내 쓰지 않습니다.
- `mode: .mock`으로 바꾼 채 커밋하지 않습니다.

### 화면 이동

- 화면 이동은 `AppRouter` 하나로 합니다. `push(_:)`, `pop()`, `popToRoot()`를 씁니다.
- 하단 탭은 `App/AppTab.swift`의 `AppTab`으로 정하고, 탭을 바꿀 때는 `router.selectTab(_:)`을 호출합니다.
- 시트와 모달은 `App/AppSheet.swift`의 `AppSheet`에 case로 등록하고 `router.presentSheet(_:)`, `router.dismissSheet()`으로 띄우고 닫습니다. 기능 화면에서 `.sheet`, `.fullScreenCover`를 직접 쓰지 않습니다. 시스템이 제공하는 화면(공유 시트 등)만 예외입니다.
- 이동할 수 있는 화면은 모두 `Route`에 case로 등록합니다. 연관값에는 `Hashable`한 값(ID 등)만 넣습니다. Model이나 ViewModel을 통째로 넣지 않습니다.
- `Route`의 case 이름은 화면 이름에서 `View`를 뺀 lowerCamelCase로 짓습니다. (`CustomsView` → `.customs`)
- `NavigationStack`과 `navigationDestination`은 `RootView` 한 곳에만 둡니다. 기능 화면에서 `NavigationLink`를 쓰지 않고 `Button`에서 `router.push(_:)`를 호출합니다.
- 화면 이동은 View에서 합니다. ViewModel이 `AppRouter`를 갖지 않습니다.
- 푸시 알림을 눌러 들어오는 화면도 `Route`로 열어 같은 경로를 탑니다.

### View

- **UI를 만들거나 고치면 반드시 10번의 세 기종에서 실행해 기기 대응을 확인합니다.**
- 순서: 프로퍼티 → `init` → `body` → 하위 View → `private func`
- `@State`, `@FocusState`는 항상 `private`으로 선언합니다.
- View는 ViewModel의 값을 읽어 그리기만 합니다. 네트워크 호출과 데이터 가공을 View에 두지 않습니다.
- 첫 데이터를 받는 동안에는 `Core/DesignSystem/Component/Skeleton`의 `SkeletonBox`로 자리 표시를 보여 줍니다.
- 요청이 실패하면 `Core/DesignSystem`의 `RetryMessageView`로 실패를 알리고 다시 시도할 수 있게 합니다. 셀러가 통관 상태를 놓치면 안 되므로 실패를 조용히 숨기지 않습니다.
- 첫 데이터 요청은 `.task`에서 합니다.
- View는 ViewModel을 직접 만들지 않고 `init`으로 받습니다.
- `#Preview`는 커밋하지 않습니다.

### ViewModel

- `@Observable final class`로 만듭니다. `ObservableObject`, `@Published`는 쓰지 않습니다.
- 순서: 공개 상태 → `private` 상태 → 의존성 → `init` → 공개 메서드 → `private` 메서드
- 서버에서 받은 데이터는 하나짜리는 옵셔널, 목록은 빈 배열로 시작합니다.
- 상태는 `hasFetched`(첫 요청이 끝났는지)와 `hasFailed`(마지막 요청이 실패했는지)로만 표현합니다. 그 밖의 로딩 enum이나 에러 문구 프로퍼티를 만들지 않습니다.
- 요청이 실패해도 기존 값은 지우지 않습니다.
- View가 읽기만 하는 값은 `private(set)`으로 선언합니다.
- `~ServiceProtocol`에만 의존하고 `init`에서 기본값 없이 주입받습니다. `BaseService`, `Endpoint`, DTO, Mapper를 직접 쓰지 않습니다.

### Model

- 화면에서 쓰기 좋은 모양으로 만듭니다. 서버 JSON 구조를 그대로 따르지 않습니다.
- `Decodable`을 채택하지 않고, DTO를 알지 못합니다.
- 서버에 없는 값은 기본값을 가진 `var`로 둡니다.

### Network

- 추가 순서는 `DTO → Endpoint → Model → Mapper → Service → ViewModel`입니다.
- **DTO**는 서버 OpenAPI 명세와 1:1로 맞춘 데이터만 가집니다. 이름 표기는 `CodingKeys`로 맞추고, 중첩 타입은 DTO의 extension 안에 둡니다. DTO에 변환 함수를 넣지 않습니다.
- **Mapper**가 DTO와 Model 사이의 변환을 모두 맡습니다. 기능마다 `enum <기능>Mapper` 하나, 변환 함수 이름은 전부 `static func map(_:)`입니다. 서버 문자열을 enum이나 `URL`로 바꾸는 일도 Mapper에서 합니다.
- **Endpoint**는 기능마다 enum을 따로 만들고 `path`, `method`만 구현합니다. `queryItems`, `body`는 필요한 경우에만 구현합니다.
- **Service**는 `any BaseServiceProtocol`을 `init`에서 기본값 없이 주입받고, `Mapper.map`으로 바꾼 Model을 돌려줍니다. DTO를 밖으로 내보내지 않습니다.
- **Mock Service**는 같은 `~ServiceProtocol`을 채택하고, 서버 없이 화면을 확인할 수 있는 가짜 Model을 돌려줍니다.
- 기능 폴더에서 `import Alamofire`를 하지 않습니다.

## 7. 컴포넌트 분리 기준

기준은 **두 번 이상 쓰이는가** 하나입니다.

| 쓰이는 곳 | 만드는 방법 | 위치 |
|---|---|---|
| 한 화면에서 한 번 | `private var <이름>View: some View` 또는 `private func <이름>View(_:) -> some View` | 그 화면 파일 안 |
| 한 기능 안에서 두 번 이상 | `struct <기능><이름>View: View` | `Feature/<기능>/View/<기능><이름>View.swift` |
| 두 기능 이상 | `struct <이름>View: View` | `Core/DesignSystem` |

- 한 번만 쓰이는 View를 미리 `struct`로 빼지 않습니다.
- `body`가 40줄을 넘으면 `private var` 하위 View로 나눕니다.
- 새로 만들기 전에 `Core/DesignSystem`과 같은 기능 폴더에 같은 역할의 컴포넌트가 있는지 먼저 찾습니다.
- 공통 컴포넌트는 `Core/DesignSystem/Component` 아래 종류별 폴더에 둡니다: `Button`, `Input`, `Overlay`, `Chip`, `Header`, `Skeleton`, `Feedback`(실패·빈 상태 안내). 맞는 폴더가 없으면 새로 만듭니다.

## 8. 코드 스타일

- 파일 맨 위에 Xcode 기본 헤더 주석을 넣습니다. 작성자 이름은 사용자가 만든 기존 파일의 표기를 따릅니다.

  ```swift
  //
  //  CustomsView.swift
  //  Kkudaero
  //
  //  Created by <작성자> on <날짜>.
  //
  ```

- 헤더 외의 주석은 커밋하지 않습니다.
- import는 알파벳 순으로 쓰고, 애플 프레임워크를 먼저 쓴 뒤 한 줄 띄우고 서드파티를 씁니다.
- 더 상속하지 않는 클래스는 `final`로 선언합니다.
- 프로토콜 구현은 프로토콜마다 `extension`을 나눠서 합니다.
- 외부에서 쓰지 않는 프로퍼티와 함수는 `private`으로 선언합니다.
- 강제 언래핑(`!`)과 강제 캐스팅(`as!`)은 쓰지 않고 `guard let`으로 빠져나옵니다.
- 한 줄이 100자를 넘거나 파라미터가 3개 이상이면 파라미터마다 줄을 바꿉니다.
- 하드코딩을 최대한 없앱니다. 헤더 키, URL, 설정값은 `HeaderType`, `Endpoint`, `Info.plist`(+ `Config.xcconfig`)를 씁니다.
- 쓰지 않는 코드를 남기지 않습니다.

## 9. Git 규칙

### 작업 유형

| 유형 | 사용 기준 |
|---|---|
| `feat` | 새로운 기능 구현 |
| `design` | 화면 및 UI 디자인 구현·변경 |
| `docs` | README, 문서 수정 |
| `fix` | 버그 수정 |
| `refactor` | 동작을 바꾸지 않는 구조 개선 |
| `hotfix` | 즉시 고쳐야 하는 치명적인 버그 |
| `chore` | 설정, 의존성 등 기타 작업 |

API 연결 작업은 `feat`를 쓰고, 이슈와 PR에 `API` 라벨을 붙입니다.

### 브랜치

- 이슈를 만든 뒤 이슈 번호에 맞는 브랜치를 만듭니다.
- 형식: `<유형>/#<이슈번호>-<작업내용>` (예: `feat/#2-customs-status`)
- 작업 브랜치에서 `main`으로 PR을 보냅니다. `develop` 브랜치는 쓰지 않습니다.

### 커밋

- 형식: `<유형>: #<이슈번호> <한글 요약>` (예: `feat: #2 통관 상태 조회 API 연결`)
- 제목은 50자 이내로 씁니다. 필요하면 본문에 자세히 적습니다.
- 목적이 다른 변경은 커밋을 나눕니다.
- 빌드가 실패하는 상태로 커밋하지 않습니다.
- 사용자가 요청할 때만 커밋하고 푸시합니다.
- 커밋 메시지에 에이전트 관련 문구(Co-Authored-By, "Generated with ..." 등)를 넣지 않습니다.

### 이슈와 PR

- 이슈 제목: `[유형] 작업 내용` (예: `[Feat] 통관 상태 조회`)
- PR 제목: `[유형/#이슈번호] 작업 내용` (예: `[Feat/#2] 통관 상태 조회`)
- PR 본문의 `## 🔗 관련 이슈`에 `- Resolved: #이슈번호`를 적습니다.
- UI를 만들거나 고쳤다면 PR에 세 기종의 스크린샷을 붙입니다.
- 1인 개발이므로 PR은 스스로 한 번 더 읽고 머지합니다.
- PR 설명에 에이전트 관련 문구를 넣지 않습니다.

## 10. 기기 대응 확인

화면(View)을 만들거나 고친 작업은 아래 세 기종 시뮬레이터에서 직접 실행해 확인한 뒤에 끝냅니다. 빌드 성공만으로 끝내지 않습니다.

| 기종 | 확인하는 이유 |
|---|---|
| iPhone 13 mini | 가장 작은 화면 |
| iPhone 18 Pro | 기준 화면 |
| iPhone 18 Pro Max | 가장 큰 화면 |

1. 시뮬레이터용으로 빌드합니다. 결과물은 git에서 제외된 `build/` 폴더에 생깁니다.

   ```bash
   xcodebuild -project Kkudaero/Kkudaero.xcodeproj -scheme Kkudaero -destination 'generic/platform=iOS Simulator' -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
   ```

2. 세 기종 각각에 대해 부팅, 설치, 실행, 스크린샷을 합니다. `<기종>`에는 위 표의 이름을, `<번들ID>`에는 프로젝트의 번들 ID를 넣습니다.

   ```bash
   xcrun simctl boot "<기종>"
   xcrun simctl bootstatus "<기종>"
   xcrun simctl install "<기종>" build/Build/Products/Debug-iphonesimulator/Kkudaero.app
   xcrun simctl launch "<기종>" <번들ID>
   xcrun simctl io "<기종>" screenshot build/<기종>.png
   xcrun simctl shutdown "<기종>"
   ```

3. 작업한 화면까지 이동해 스크린샷을 열어 보고 아래를 확인합니다.
   - 잘리거나 겹치는 글자, 버튼, 이미지가 없는가
   - 13 mini에서 내용이 넘치면 스크롤로 끝까지 볼 수 있는가
   - Pro Max에서 한쪽으로 쏠리거나 어색하게 비는 곳이 없는가
   - 노치·다이내믹 아일랜드·홈 인디케이터에 가려지는 요소가 없는가
   - 송장번호처럼 입력하는 화면이면 키보드가 올라왔을 때 입력창과 버튼이 가려지지 않는가

4. 문제가 있으면 고친 뒤 세 기종을 처음부터 다시 확인합니다.
5. 끝낼 때 세 기종에서 확인한 결과를 사용자에게 알립니다. 확인하지 못한 기종이나 화면이 있으면 그대로 알립니다.

- 시뮬레이터를 조작하는 전용 도구가 있으면 `simctl` 대신 그 도구를 써도 됩니다.
- 해당 기종의 시뮬레이터가 설치되어 있지 않으면 다른 기종으로 바꾸지 말고 사용자에게 알립니다.

## 11. 끝내기 전 확인

1. 2번의 명령으로 빌드가 성공했는가
2. 새 타입 이름이 4번의 표와 맞는가
3. DTO와 Model에 변환 코드가 없고, 변환이 전부 Mapper에 있는가
4. 계산 로직이나 콘텐츠를 앱에 직접 쓰지 않았는가
5. 비밀값이 코드·`Info.plist`에 없고, 개인정보를 로그에 남기지 않았는가
6. 한 번만 쓰이는 View를 `struct`로 빼지 않았는가
7. 헤더 주석이 있고, 그 외 주석과 `#Preview`는 없는가
8. 화면을 건드렸다면 10번의 세 기종에서 실행해 확인했는가
9. `BaseService.shared`를 직접 쓰거나 `init`에 기본값을 준 곳이 없는가
10. 새 화면을 `Route`와 `RootView`에 등록했고, `NavigationLink` 대신 `AppRouter`로 이동하는가
