Playwright
1. Tạo 1 folder code mới tên là pw-course, khởi tạo Playwright. Hãy thử đọc code và tư
duy để sửa test 'has title' (nằm trong file tests/example.spec.ts) thành:
-> tạo 1 thư mục tên pw-course o ổ D
-> đứng trong thư mục pw-course click phải chọn open git bash here
-> Show gitbash go npm init playwright@latest -> enter -> yes ->yes -> show happy hacking là done
-> tại gitbash go code .  để mở visual studio
-> ở visual studio chọn test > test-> example.spec.ts


a. Truy cập trang web: https://material.playwrightvn.com/
-> tại  test-> example.spec.ts thay title = https://material.playwrightvn.com/

b. Kiểm tra rằng Title contains text "Tài liệu học automation test"
-> tại  test-> example.spec.ts thay toHaveTitle (/Tài liệu học automation test/)

2. Sửa test 'get started link':
a. Truy cập trang: https://material.playwrightvn.com/
-> tại  test-> example.spec.ts thay goto = https://material.playwrightvn.com/

b. Click vào link chứa text: "Bài học 1: Register Page"
-> tại  test-> example.spec.ts thay getByRole ("Bài học 1: Register Page")

c. Kiểm tra trang web có chứa thẻ heading với nội dung: "User Registration"

Git
1. Tạo repo (repo mới) với tên tương ứng với bài tập ở phần Playwright và push lên
GitHub.
- truy cập website: github.com -> có login acc -> click btn new respon -> repository name: pw-course > click btn Create
- kéo xuống chọn SSH và copy
- vô vscode > terminal chọn gitbash > 
	--- git init
	--- git add .
	--- git commit -m"init project"
	--- git remote add origin passcaidacopySSH_pw-course
	--- git push origin main (or master tùy)  
- quay lại website github.com refresh lại sẽ thấy file vừa đẩy lên
  
2. Tạo thư mục mới: git-course, tạo mới 1 file: answer.txt
-> tạo 1 thư mục tên pw-course o ổ D
-> đứng trong thư mục pw-course click phải chọn open git bash here
-> show gitbash gõ code .
-> show vscode
-> tại vscode click + new file đặt tên là answer.txt

a. Ghi vào đó nội dung: là câu trả lời cho câu hỏi sau: Câu lệnh để cài đặt email và
name là gì?
	trong file answer.txt gõ
	- Email:
		git config --global user.email "<email>"
b. Setup lại name của bạn về "Udemy - <tên của bạn>"
	trong file answer.txt gõ
	- Name:
		git config --global user.name "<name>"
c. Commit.
d. Tạo repo mới trên GitHub với tên git-course và push code của bài 2 lên
GitHub.
- truy cập website: github.com -> có login acc -> click btn new respon -> repository name: git-course > click btn Create
- vào terminal go:
	--- git init
	--- git add .
	--- git commit -m"init project"
	--- git remote add origin passcaidacopySSH_git-course
	--- git push origin main (or master tùy)  

e. Invite collaborators cho repo: ngaquynh1410, walter-dmt88, Pham-Uyen,
minhphong306
	--- sau khi push code lên thì tại cửa sổ có phần setting, chọn collaborators. mời acc khác vào chấm bài
