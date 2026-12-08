# Xử lý merge conflict ngày 08/12/2026

## Phạm vi

- Nhánh hiện tại: `feature/update-ui-authen`, HEAD trước xử lý: `a137b6d3`.
- Merge đang chờ hoàn tất với `6b52a77795198bb8c6095d00d17b2382ada16b37`.
- Chỉ xử lý ba đường dẫn conflict; các thay đổi khác đã có trong index được giữ nguyên. Không commit hoặc push.

## Cách giải quyết

- `candidate/talentpool/repository/TalentPoolCandidateRepository.java`: bỏ file ở package cũ, giữ bản đã chuyển sang `talentpool/repository`. Đối chiếu diff cho thấy toàn bộ truy vấn, chữ ký và phần ghi chú của nhánh hiện tại đã có trong bản mới; chỉ package và import thay đổi.
- `jobposting/repository/JobPostingRepository.java`: giữ `findActiveDepartmentIds(now)` từ nhánh được merge. `CareerPortalService` đang gọi phương thức này. Giữ import `ApplicationRepository` theo cấu trúc package mới.
- `talentpool/service/TalentPoolService.java`: gỡ hai khối marker chỉ khác thụt dòng; giữ cách thụt dòng của nhánh hiện tại tại các khối đó và giữ package/import đã refactor.
- Đã stage ba đường dẫn trên để Git ghi nhận resolve; không tạo merge commit.

## Xác minh

- `git ls-files -u`: không còn entry unmerged.
- `git diff --cached --check` cho các file liên quan: đạt.
- Quét marker conflict trong mã nguồn và các file ngoài `docs`, `target`, `node_modules`: không còn marker.
- Đã rà soát diff rename của repository và service để kiểm tra không mất logic của nhánh hiện tại.
- Maven đã biên dịch thành công 359 file mã nguồn và 162 file mã test với Java 21.
- Tám bộ test được chọn: `TalentPoolReadUnitTests`, `TalentPoolBookmarkTests`, `TalentPoolDecisionUnitTests`, `TalentPoolRecommendationTests`, `TalentPoolSelectionReviewTests`, `TalentPoolSuggestionTests`, `PublicJobSearchTests`, `CareerPortalControllerTests`. Test chưa được thực thi: Maven thất bại ở bước tải dependency của Surefire 3.5.6, với lỗi `Connection reset` và `No such host is known (repo.maven.apache.org)`.
- Lệnh xác minh cuối: `mvn -B -ntp -Dmaven.wagon.http.retryHandler.count=1 -Daether.connector.connectTimeout=15000 -Daether.connector.requestTimeout=30000 -Dtest=TalentPoolReadUnitTests,TalentPoolBookmarkTests,TalentPoolDecisionUnitTests,TalentPoolRecommendationTests,TalentPoolSelectionReviewTests,TalentPoolSuggestionTests,PublicJobSearchTests,CareerPortalControllerTests test`.
- Trước đó Maven offline thiếu dependency trong cache; lần tải online đầu bị đứng và được dừng, sau đó chạy lại với thời gian chờ mạng giới hạn. Không sửa `pom.xml` để né lỗi môi trường.
- Chưa chạy integration test với SQL Server hoặc toàn bộ test suite.
