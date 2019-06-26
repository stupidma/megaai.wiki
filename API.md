```
syntax = "proto3";

// 座位状态
enum SeatStatus {
    VACANT = 0;         // 空缺
    FOLDED = 1;         // 已弃牌
    PLAYING = 2;        // 游戏中
    ALLED_IN = 3;       // 已全下
}

// 动作类型
enum ActionType {
    FOLD = 0;           // 弃牌
    CHECK_CALL = 1;     // 看牌 or 跟注
    BET_RAISE = 2;      // 下注 or 加注
    ALL_IN = 3;         // 全下
}

// 牌局阶段
enum Phase {
    PREFLOP = 0;        // 翻牌前
    FLOP = 1;           // 翻牌，3张公共牌
    TURN = 2;           // 转牌，第4张牌
    RIVER = 3;          // 河牌，第5张牌
    SHOWDOWN = 4;       // 比牌阶段
}

// 座位信息
message Seat {
    int32 uid = 1;                  // 选手UID
    bool is_bot = 2;                // 机器人标志
    double balance = 3;              // 筹码余额
    SeatStatus status = 4;          // 座位状态
    double inpot = 5;                // 当前座位选手在当前手牌中总投入筹码数量
    double in_current_pot = 6;       // 当前座位选手，在当前手牌中的当前一轮，投入的筹码数量
}

message Table {
    repeated Seat seats = 1;        // 座位信息
    bytes community = 2;            // 公共牌信息，共5张牌
    Phase phase = 3;                // 牌局阶段
    double pot = 4;                  // 底池数量
}

message Pocket {
    int32 uid = 1;                  // 选手UID
    fixed32 pocket = 2;             // 选手手牌
}

message Action {
    int32 uid = 1;                  // 选手UID
    ActionType type = 2;            // 操作类型, 弃牌、跟注、下注、加注、全下等
    double amount = 3;               // 操作筹码数量
}

message RequestAction {
    int32 uid = 1;                  // 选手UID
    int32 duration = 2;             // 思考时间, 这个由调度系统来实现, 可以去掉也可以传0
}

message Hand {
    Pocket pocket = 1;              // 口袋信息，包含昵称和手牌
    double winnings = 2;             // 比牌时，当前手牌赢取的筹码数量, 需要确认时报包含选手自身的筹码数量
}

message Showdown {
    repeated Hand hand = 1;         // 比牌信息
}

message ToBot {
    int32 hand_id = 1;                      // 牌局id
    oneof payload {
        Table table = 2;                    // 牌桌信息
        Action action = 3;                  // 动作信息
        Phase phase = 4;                    // 阶段信息
        Pocket pocket = 5;                  // 口袋信息
        RequestAction request_action = 6;   // 请求动作
        bytes community = 7;                // 下一轮公共牌
        Showdown show_down = 8;             // 结束信息
    }
}

message FromBot {
    int32 hand_id = 1;                      // 牌局id
    oneof payload {
        Action action = 2;                  // 动作信息
    }
}
```

On the wire, only messages `FromBot` and `ToBot` are transmitted. These messages should be prefixed by their length as a big-endian short integer.

Here's some example code for a ToBot message:

```kotlin
        val human = PokerProtos.Seat.newBuilder()
            .setUid(1)
            .setIsBot(false)
            .setBalance(10000.0)
            .setInpot(25.0)
            .setInCurrentPot(25.0)
            .setStatus(PokerProtos.SeatStatus.PLAYING)
            .build()
        val bot = PokerProtos.Seat.newBuilder()
            .setUid(2)
            .setIsBot(true)
            .setBalance(10000.0)
            .setInpot(50.0)
            .setInCurrentPot(50.0)
            .setStatus(PokerProtos.SeatStatus.PLAYING)
            .build()
        val empty = PokerProtos.Seat.newBuilder().setUid(0).build()
        val seats = listOf(human, bot, empty, empty, empty, empty, empty, empty, empty, empty)

        val table = PokerProtos.Table.newBuilder()
            .addAllSeats(seats)
            .setCommunity(ByteString.EMPTY)
            .setPhase(PokerProtos.Phase.PREFLOP)
            .setPot(75.0)
        val tobot = PokerProtos.ToBot.newBuilder()
            .setTable(table)
            .build()
        val ba = tobot.toByteArray()
        output.writeShort(ba.size.toShort())
        output.writeFully(ba, 0, ba.size)
```

