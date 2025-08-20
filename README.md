# kinkisain<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>消耗品 発注確認</title>
    <!-- Tailwind CSSを読み込み -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- EmailJSライブラリを読み込み -->
    <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>
    <script type="text/javascript">
        // EmailJSの初期化
        // TODO: ここにあなたのEmailJSの公開キーを入力してください
        (function() {
            emailjs.init({
                publicKey: "YOUR_PUBLIC_KEY",
            });
        })();
    </script>
    <style>
        /* 簡単なアニメーション効果 */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .fade-in {
            animation: fadeIn 0.5s ease-out forwards;
        }
    </style>
</head>
<body class="bg-gray-100 flex items-center justify-center min-h-screen font-sans">

    <div class="w-full max-w-md mx-4 bg-white rounded-xl shadow-lg p-8 fade-in">
        
        <div class="text-center mb-8">
            <h1 class="text-3xl font-bold text-gray-800">消耗品 発注確認</h1>
            <p class="text-gray-500 mt-2">内容を確認して発注してください</p>
        </div>

        <!-- 発注内容表示エリア -->
        <div class="space-y-6">
            <div class="p-4 bg-gray-50 rounded-lg border border-gray-200">
                <p class="text-sm font-semibold text-gray-600">品名</p>
                <p id="item-name" class="text-2xl font-bold text-indigo-600">-</p>
            </div>

            <div class="p-4 bg-gray-50 rounded-lg border border-gray-200">
                <label for="quantity" class="text-sm font-semibold text-gray-600 block mb-2">発注数量</label>
                <input type="number" id="quantity" value="1" min="1" class="w-full p-3 text-lg border-gray-300 rounded-md focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 transition">
            </div>
        </div>

        <!-- 発注ボタン -->
        <div class="mt-8">
            <button id="order-button" class="w-full bg-indigo-600 text-white font-bold py-4 px-4 rounded-lg hover:bg-indigo-700 focus:outline-none focus:ring-4 focus:ring-indigo-500 focus:ring-opacity-50 transition-transform transform hover:scale-105">
                <span id="button-text">この内容で発注する</span>
                <span id="button-spinner" class="hidden">
                    <svg class="animate-spin h-5 w-5 text-white inline-block" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                    </svg>
                    送信中...
                </span>
            </button>
        </div>

        <!-- メッセージ表示エリア -->
        <div id="message-box" class="mt-6 text-center text-sm h-5"></div>

    </div>

    <script>
        window.onload = function() {
            // URLから 'item' パラメータを取得
            const urlParams = new URLSearchParams(window.location.search);
            const itemName = urlParams.get('item');

            const itemNameElement = document.getElementById('item-name');
            const orderButton = document.getElementById('order-button');
            const messageBox = document.getElementById('message-box');
            const buttonText = document.getElementById('button-text');
            const buttonSpinner = document.getElementById('button-spinner');

            if (itemName) {
                // URLデコードして表示
                itemNameElement.textContent = decodeURIComponent(itemName);
            } else {
                itemNameElement.textContent = '品名が指定されていません';
                itemNameElement.classList.add('text-red-500');
                orderButton.disabled = true;
                orderButton.classList.add('bg-gray-400', 'cursor-not-allowed');
                orderButton.classList.remove('bg-indigo-600', 'hover:bg-indigo-700');
            }

            // 発注ボタンがクリックされたときの処理
            orderButton.addEventListener('click', function() {
                const quantity = document.getElementById('quantity').value;

                // ボタンをローディング状態にする
                setLoading(true);
                messageBox.textContent = '';

                // EmailJSに渡すパラメータを設定
                const templateParams = {
                    item_name: itemName,
                    quantity: quantity,
                    // TODO: ここに発注担当者のメールアドレスを入力してください
                    to_email: '発注担当者のメールアドレス' 
                };
                
                // TODO: 以下のIDをあなたのEmailJSの情報に書き換えてください
                const serviceID = 'YOUR_SERVICE_ID';
                const templateID = 'YOUR_TEMPLATE_ID';

                // EmailJSでメールを送信
                emailjs.send(serviceID, templateID, templateParams)
                    .then(function(response) {
                       console.log('SUCCESS!', response.status, response.text);
                       showMessage('発注メールを送信しました。', 'success');
                       setLoading(false);
                    }, function(error) {
                       console.log('FAILED...', error);
                       showMessage('メールの送信に失敗しました。', 'error');
                       setLoading(false);
                    });
            });

            // ローディング状態を切り替える関数
            function setLoading(isLoading) {
                orderButton.disabled = isLoading;
                if (isLoading) {
                    buttonText.classList.add('hidden');
                    buttonSpinner.classList.remove('hidden');
                    orderButton.classList.add('cursor-wait');
                } else {
                    buttonText.classList.remove('hidden');
                    buttonSpinner.classList.add('hidden');
                    orderButton.classList.remove('cursor-wait');
                }
            }
            
            // メッセージを表示する関数
            function showMessage(text, type) {
                messageBox.textContent = text;
                if (type === 'success') {
                    messageBox.className = 'mt-6 text-center h-5 text-green-600 font-semibold';
                } else if (type === 'error') {
                    messageBox.className = 'mt-6 text-center h-5 text-red-600 font-semibold';
                }
                // 5秒後にメッセージを消す
                setTimeout(() => {
                    messageBox.textContent = '';
                }, 5000);
            }
        };
    </script>
</body>
</html>-dai2-sketch.github.io
