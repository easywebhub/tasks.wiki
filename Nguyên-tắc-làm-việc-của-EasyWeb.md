

## Nguyên tắc làm việc
> gồm 5 nguyên tắc cơ bản, áp dụng từ tháng 10/2016.

1. **Trách nhiệm tạo Công Việc cho mình**
  
    - từ yêu cầu do thành viên khác đưa ra
    - tự đề ra để cải thiện công việc.
    - Không chỉ áp dụng cho cá nhân, mà cho nhóm hoặc tổ chức lớn hơn

2. **Công Việc phải có mô tả, có trạng thái , và có liên kết với Công việc khác**
    - Dùng Issues để thể hiện Công Việc
    - Trạng thái được mô tả bởi `Label`
    - Liên kết nằm trên cùng của phần mô tả và link tới `Issue` công việc tương ứng
 
3. **Trao đổi phải dựa trên Công Việc, hạn chế trao đổi trực tiếp (không hiệu quả) và cần lưu trữ lâu dài**
    - `Comment` trong `Issue` là cách trao đổi gián tiếp và lưu trữ hiệu quả
    - Đính kèm link `Code Commit` là cách hữu ích để biết rõ vấn đề đang trao đổi
    - kèm các các `Issue` liên quan để liên kết thông tin
    - giải thích [hạn chế trao đổi trực tiếp không hiệu quả](https://github.com/easywebhub/tasks/blob/master/TraoDoiTrucTiepHieuQua.md)
 
4. **Yêu cầu Công Việc được chia từ trên xuống theo thứ tự**
    1. Yêu Cầu lớn được chia thành nhiều Yêu Cầu nhỏ hơn và giao cho từng cá nhân phụ trách.
    2. Người nhận Yêu cầu tạo `Issues` theo nguyên tắc 2, `Comment` bên dưới Issue của Yêu Cầu lớn để xác nhận là đã tiếp nhận yêu cầu nhỏ.
    3. Người đưa Yêu Cầu cập nhật link Issues cho từng Yêu cầu nhỏ đã giao
    4. Người đưa Yêu Cầu theo dõi và nhắc nhở cập nhật trạng thái từng Yêu Cầu nhỏ
  
5. **Báo Cáo Công Việc được cập nhật từ dưới lên theo thứ tự**
    1. nhận báo cáo Trạng thái từ Công việc bên dưới
    2. đánh giá độ chính xác của trạng thái vừa nhận
    3. cập nhật Trạng Thái cho Công Việc hiện tại
    4. báo cáo Trạng Thái thực hiện cho Yêu Cầu đã nhận
 - format báo cáo:   `Trạng Thai` - Tiêu đề công việc - Link chi tiết - Ghi chú

### 2. Mục đích

Việc đề ra 5 nguyên tắc này nhằm giúp team trở nên gắn kết, trao đổi, phối hợp công việc hiệu quả nhưng vẫn cho phép linh hoạt theo điều kiện của từng cá nhân. Mỗi cá nhân được chủ động, tự do trong việc thực hiện nhưng vẫn bảo đảm được tính trách nhiệm, tuân thủ để hoàn thành tốt nhất công việc được giao. 

Các nguyên tắc này sẽ liên tục được nhắc nhở, vận dụng trong công việc, giữa các thành viên với nhau để rèn luyện, hình thành nên thói quen, thái độ tích cực hướng tới kết quả tốt hơn cho mỗi cá nhân cũng như thành công của tập thể EasyWeb.

### 3. Giải thích 

  Trong 5 nguyên tắc trên, nguyên tắc số 1. "**Trách Nhiệm tạo Công Việc cho mình**" là quan trọng và cơ bản nhất. 

Với mỗi cá nhân, tạo ra Công Việc là Trách Nhiệm của bản thân, không phải của một ai khác. Người khác (có thể là cấp trên, đồng nghiệp, ...) chỉ cần đưa ra **yêu cầu** rõ ràng, còn giải pháp, các bước thực hiện để đáp ứng yêu cầu đó phải do chính người nhận tạo ra. Hơn nữa, cá nhân cần tích cực đề ra giải pháp để cải thiện công việc của mình, không nên bị ràng buộc bởi những giải pháp hiện tại. Đây chính là tinh thần tích cực, không ngừng cầu tiến mà từng cá nhân tham gia EasyWeb phải có và luôn luôn phát huy.

Ngoài ra "... **cho mình**" ở đây không chỉ nói tới một cá nhân, mà là một nhóm, hoặc một tổ chức lớn hơn trong EasyWeb. Từng cá nhân tích cực, từng nhóm tích cực thì chắc chắc EasyWeb sẽ không ngừng vươn xa, và đạt tới những thành quả to lớn.

Khác với các môi trường làm việc khác, EasyWeb nhấn mạnh 3 tiêu chí quan trọng nhất mà mỗi Công Việc cần có trong nguyên tắc số 2. "**Công Việc phải có mô tả, có trạng thái , và có liên kết với Công việc khác**`

Chúng tôi, EasyWeb team, không đặt nặng vấn đề **timeline, deadline** khi nói về Công Việc. Nếu mỗi cá nhân có thể tự giác, mô tả đầy đủ cho Công Việc mình thực hiện, và biết rõ nó liên quan, kết nối với Công Việc khác ra sao, thì việc ước lượng timeline thực hiện là điều tự nhiên, và không cần nhấn mạnh . **Không ai biết rõ hơn bản thân về Công Việc đang, sẽ thực hiện** là thông điệp mà các thành viên của EasyWeb cần ghi nhớ, để tự chủ trong kiểm soát Công Việc và trạng thái của nó. 

Bằng việc sử dụng công cụ github (gitlab hoặc tương đương), Công Việc được hiện thực bởi tính năng `Issues`, giúp cho chúng ta dễ dàng mô tả và liên kết với các Issues khác. Ngoài ra, để cập nhật được trạng thái Công Việc, dễ dàng nhanh chóng như đủ các tình huống gặp phải, thì việc áp dụng `Label` cũng cần tìm hiểu, quy chuẩn cho khoa học, hiệu quả.

  Ngoài việc quản lý Công việc của cá nhân, Github cũng là công cụ hiệu quả trong môi trường team-work, được nêu trong Nguyên tắc thứ 3 "**Trao đổi phải dựa trên Công Việc, hạn chế trao đổi trực tiếp và cần lưu trữ lâu dài**"

Nguyên tắc này tập trung vào phần trao đổi, tương tác giữa các thành viên trong EasyWeb. Đây là vấn đề ảnh hưởng nhất đến hiệu quả công việc, là vấn đề mà toàn team EasyWeb phải luôn luôn rèn luyện để làm tốt hơn. 

Theo thói quen, tính cách cá nhân, mọi người thường thích trao đổi trực tiếp, tức thời hơn là trao đổi gián tiếp. Nói chuyện trực tiếp, điện thoại hoặc dùng Skype thường dễ dàng và quen thuộc hơn là trao đổi bằng cách để lại thông điệp, như `Comment` trên GitHub (hoặc email). Nhưng trao đổi trực tiếp có nhiều hạn chế, đó là việc trao đổi thường không tập trung vào vấn đề hoặc Công Việc cụ thể, và khi nội dung trao đổi ít được mô tả rõ ràng, logic và tệ hại hơn là gây hiểu lầm, chưa kể là rất dễ bị quên. Trao đổi trực tiếp phụ thuộc rất nhiều vào kĩ năng diễn đạt, ngôn ngữ giữa hai cá nhân, và có khi mức độ quen biết nhau.

Nguyên tắc thứ 3 đề cao cách tương tác gián tiếp, sử dụng `Comment` trên chính nội dung, Issues cần trao đổi. Và để cụ thể hơn, hãy Comment lên từng phần thay đổi trong `Code Commit` công việc vừa cập nhật. Tất nhiên, điều này đòi hỏi khi viết Code (hoặc thay đổi nội dung) hãy Commit cho khoa học, hợp lý để dễ dàng cho việc tương tác sau này. 

Sử dụng comment, các bạn cũng không cần lo về việc thông tin sai lệch, hiểu lầm hoặc bị quên, và cũng không phụ thuộc nhiều vào kĩ năng của nhau, vì viết ra nội dung bao giờ cũng chính xác, logic hơn nói.

Trên đây là ba nguyên tắc quan trọng nhất, và EasyWeb cũng bổ sung 2 nguyên tắc nữa, giúp các cá nhân dễ định hướng khi tương tác, trao đổi với nhau. 

 Nguyên tắc 4: `Top-Down`: "**Yêu cầu Công Việc được chia từ trên xuống theo thứ tự**"
 
 Nguyên tắc 5: `Bottom-Up`: "**Báo Cáo Công Việc được cập nhật từ dưới lên theo thứ tự**", 

Trên đây là giải thích sơ lược 5 Nguyên tắc cơ bản của EasyWeb, mỗi cá nhân cần dành thời gian review để hiểu thêm và vận dụng cho hợp lý vào thực tế. Để được như vậy, trước hết chúng ta cần tuân thủ, bám sát yêu cầu mà các Nguyên tắc đưa ra, thường xuyên rèn luyện áp dụng vào từng vấn đề cụ thể để biến thành thói quen, và là kĩ năng quan trọng trong làm việc.

Chúc các bạn có nhiều vận dụng sáng tạo, cũng như đưa ra những đóng góp để liên tục cải thiện các Nguyên tắc bên trên.

Cảm ơn các bạn đã dành thời gian đọc thông tin này!