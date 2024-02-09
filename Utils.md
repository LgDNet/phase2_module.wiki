## Utils update

### V1. pickle manager, dataset manager

> 데이터셋 호출 내용 변경
- 기존 호출 방식
    - `from phase2_module.data.load import Data`
- 변경 방식
    - `from phase2_module.src.utils.dataset import Data`

> 피클 관리 객체 생성
- metadata_directory
    - 피클 파일들이 담겨 있는 디렉터리 리스트 -> 전처리 클래스에 필요한 피클을 가져오기 위한 프로퍼티
- save 
    - 피클 저장
    - directory: str = 피클을 저장 할 디렉터리 이름
        - 디렉터리가 존재 하지 않는다면 새롭게 생성 된 후 저장됨
    - name: str = 피클을 저장 할 이름
    - prefix: Optional[str] = default[None] 기본값으로 None을 갖고 있으며, 피클을 저장할 이름 외에 고정값을 넣어줄 경우 사용
- load
    - 한 개의 피클 불러오기
    - pkl_type: str = 피클을 불러올 디렉터리
    - pkl_name: str = 불러올 피클 이름
- loads
    - 여러개의 피클 불러오기
    - directory: str = 피클 파일이 저장되어 있는 디렉터리
- map
    - 빌트인 되어있는 `map` 함수 커스터마이징
    - function: Callable = 호출 할 함수 오브젝트 주소
    - datas: 리스트로 저장되어 있는 데이터
   

<details>
<summary>변경된 폴더 구조</summary>
<img width="324" alt="image" src="https://github.com/LgDNet/phase2_module/assets/118493627/0762d6dd-0141-4767-a685-9319adad38de">
</details>

<details>
<summary><h3>Example</h3></summary>

- [jupyter-notebook](https://github.com/LgDNet/phase2_module/blob/main/example/example.ipynb)

</details>

