# energycheck-releases

ZiegoEnergyCheck 자동 업데이트 배포 저장소.

- `appcast.xml` : 최신 버전/다운로드 URL/체크섬 (AutoUpdater.NET 이 이 파일을 읽음)
- 릴리즈 zip 은 이 저장소의 GitHub Releases 에 첨부로 올림

클라이언트(ZiegoEnergyCheck)는 `Form1.AutoUpdate.cs` 에서 이 저장소의
`main/appcast.xml` 을 raw URL 로 확인한다.
