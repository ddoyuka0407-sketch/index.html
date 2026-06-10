<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>和食ダイニング 花みずき</title>

<style>
    body {
        margin: 0;
        font-family: "Yu Gothic", sans-serif;
        line-height: 1.6;
        color: #333;
    }

    header {
        background: url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1200")
                    center/cover;
        height: 70vh;
        color: white;
        display: flex;
        justify-content: center;
        align-items: center;
        text-align: center;
    }

    header h1 {
        font-size: 3rem;
        margin-bottom: 10px;
    }

    header p {
        font-size: 1.2rem;
    }

    section {
        padding: 60px 20px;
        max-width: 1000px;
        margin: auto;
    }

    h2 {
        text-align: center;
        margin-bottom: 30px;
    }

    .menu-container {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 20px;
    }

    .menu-item {
        border: 1px solid #ddd;
        border-radius: 10px;
        padding: 20px;
        text-align: center;
    }

    .menu-item h3 {
        margin-top: 0;
    }

    .info {
        background-color: #f8f8f8;
        border-radius: 10px;
        padding: 30px;
    }

    footer {
        background-color: #333;
        color: white;
        text-align: center;
        padding: 20px;
    }

    @media (max-width: 768px) {
        header h1 {
            font-size: 2rem;
        }
    }
</style>
</head>

<body>

<header>
    <div>
        <h1>和食ダイニング 花みずき</h1>
        <p>旬の食材と心を込めたおもてなし</p>
    </div>
</header>

<section>
    <h2>おすすめメニュー</h2>

    <div class="menu-container">
        <div class="menu-item">
            <h3>特選海鮮丼</h3>
            <p>新鮮な魚介を贅沢に盛り付けました。</p>
            <strong>1,800円</strong>
        </div>

        <div class="menu-item">
            <h3>和牛ステーキ御膳</h3>
            <p>厳選和牛を香ばしく焼き上げた人気メニュー。</p>
            <strong>2,500円</strong>
        </div>

        <div class="menu-item">
            <h3>季節の天ぷら定食</h3>
            <p>旬の食材をサクサクの天ぷらで。</p>
            <strong>1,500円</strong>
        </div>
    </div>
</section>

<section>
    <h2>店舗情報</h2>

    <div class="info">
        <p><strong>営業時間：</strong>11:00〜15:00 / 17:00〜22:00</p>
        <p><strong>定休日：</strong>毎週水曜日</p>
        <p><strong>住所：</strong>神奈川県横浜市○○区○○1-2-3</p>
        <p><strong>電話番号：</strong>045-123-4567</p>
    </div>
</section>

<section>
    <h2>アクセス</h2>

    <iframe
        src="https://www.google.com/maps/embed?pb="
        width="100%"
        height="350"
        style="border:0;"
        allowfullscreen=""
        loading="lazy">
    </iframe>
</section>

<footer>
    <p>© 2026 和食ダイニング 花みずき All Rights Reserved.</p>
</footer>

</body>
</html>
