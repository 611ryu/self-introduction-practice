<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>自己紹介 - 板山 琉雅</title>
</head>
<body>
  <h1>自己紹介</h1>

  <h2>プロフィール</h2>
  <p>名前：板山 琉雅</p>
  <p>年齢：20歳</p>
  <p>出身地：大阪府</p>
  <p>趣味：プログラミング、マインクラフト、動画編集</p>

  <h2>好きなもの</h2>
  <ul>
    <li>ヨーグルト</li>
    <li>納豆と味噌汁</li>
    <li>ラーメン</li>
  </ul>

  <h2>今年の目標</h2>
  <ol>
    <li>PHPとLaravelをマスターする</li>
    <li>毎日コードを書いてGitHubに草を生やす</li>
    <li>オリジナルのWebアプリやポートフォリオを作成する</li>
  </ol>

  <h2>リンク</h2>
  <a href="https://github.com/611ryu" target="_blank">私のGitHub</a>

  <h2>好きな風景</h2>
  <img src="landscape.jpg" alt="好きな風景" width="400">

  <h2>お問い合わせ</h2>
  <form action="/submit" method="POST">
    <div>
      <label for="name">お名前：</label>
      <input type="text" id="name" name="name" required>
    </div>
    <div>
      <label for="category">お問い合わせ種別：</label>
      <select id="category" name="category">
        <option value="general">一般的なお問い合わせ</option>
        <option value="feedback">ご意見・ご要望</option>
      </select>
    </div>
    <div>
      <label for="message">お問い合わせ内容：</label>
      <textarea id="message" name="message" required></textarea>
    </div>
    <button type="submit">送信する</button>
  </form>
</body>
</html>
