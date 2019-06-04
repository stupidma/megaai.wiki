`syntax = "proto3";`

`// 座位状态`
`enum SeatStatus {`
    `VACANT = 0;         // 空缺`
    `FOLDED = 1;         // 已弃牌`
    `PLAYING = 2;        // 游戏中`
    `ALLED_IN = 3;       // 已全下`
`}`

`// 动作类型`
`enum ActionType {`
    `FOLD = 0;           // 弃牌`
    `CHECK_CALL = 1;     // 看牌 or 跟注`
    `BET_RAISE = 2;      // 下注 or 加注`
    `ALL_IN = 3;         // 全下`
`}`

`// 牌局阶段`
`enum Phase {`
    `PREFLOP = 0;        // 翻牌前`
    `FLOP = 1;           // 翻牌，3张公共牌`
    `TURN = 2;           // 转牌，第4张牌`
    `RIVER = 3;          // 河牌，第5张牌`
    `SHOWDOWN = 4;       // 比牌阶段`
`}`

`// 座位信息`
`message Seat {`
    `string name = 1;                // 选手昵称`
    `bool is_bot = 2;                // 机器人标志`
    `float balance = 3;              // 筹码余额`
    `SeatStatus status = 4;          // 座位状态`
    `float inpot = 5;                //`
    `float in_current_pot = 6;       //`
`}`

`message Table {`
    `repeated Seat seats = 1;        // 座位信息`
    `repeated bytes board = 2;       // 公共牌信息，共5张牌`
    `Phase phase = 3;                // 牌局阶段`
    `float pot = 4;                  // 底池数量`
`}`

`message Pocket {`
    `string name = 1;                // 选手昵称`
    `fixed32 pocket = 2;             // 选手手牌`
`}`

`message Action {`
    `string name = 1;                // 选手昵称`
    `ActionType type = 2;            // 操作类型, 弃牌、跟注、下注、加注、全下等`
    `float amount = 3;               // 操作筹码数量`
`}`

`message RequestAction {`
    `string name = 1;                // 选手类型`
    `int32 duration = 2;             // ???`
`}`

`message Hand {`
    `Pocket pocket = 1;              // 口袋信息，包含昵称和手牌`
    `float winnings = 2;`
`}`

`message Showdown {`
    `repeated Hand hand = 1;         // 比牌信息`
`}`

`message ToBot {`
    `int32 hand_id = 1;                      // 牌局id`
    `oneof payload {`
        `Table table = 2;                    // 牌桌信息`
        `Action action = 3;                  // 动作信息`
        `Phase phase = 4;                    // 阶段信息`
        `Pocket pocket = 5;                  // 口袋信息`
        `RequestAction request_action = 6;   // 请求动作`
        `bytes community = 7;                // 下一轮公共牌`
    `}`
`}`

`message FromBot {`
    `int32 hand_id = 1;                      // 牌局id`
    `oneof payload {`
        `Action action = 2;                  // 动作信息`
    `}`
`}`