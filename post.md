# 文章

``` ts
class post {
  title: string;
  // 类型
  type: string;
  // 创建日期
  date: Date;
  // 更新日期
  updateDate: Date;
  // 内容 html
  content: string；
  // 源文件 markdown 或其他
  source: string;
  // 作者
  author: ObjectID;
  // 评论框
  commentsBox: commentsBox;
  // 分类
  categories: string[];
  // 标签
  tags: string[];
}
```