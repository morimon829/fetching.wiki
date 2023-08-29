@startuml

ImageLoading --|> DealerAnswer
DealerAnswer --|> ChildAnswer
ChildAnswer --|> GameResult
GameResult --|> ImageLoading

class ImageLoading {
    + int player1score プレイヤー1スコア
    + int player2score プレイヤー2スコア
    + int player3score プレイヤー3スコア
}

class DealerAnswer {
    + Image img 取り込み画像データ
    + Vector2 startPos 円開始位置
    + Vector2 endPos 円終了位置
}

class ChildAnswer {
    + Image img 取り込み画像データ
    + Vector2 startPos 円開始位置
    + Vector2 endPos 円終了位置
}

class GameResult {
    + Vector2 startPos 円開始位置
    + Vector2 endPos 円終了位置
}

@enduml