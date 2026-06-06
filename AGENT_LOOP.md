# Agent Loop シーケンス図

## 起動フロー

```mermaid
sequenceDiagram
    participant M as main()
    participant TS as Temporal Server
    participant W as Worker

    M->>TS: Client.connect()
    M->>W: Worker(workflows=[AgentWorkflow], activities=[generate_content, dynamic_tool_activity])
    W->>TS: タスクキュー監視開始
    Note over W,TS: "gemini-agent-python-task-queue"
```

## エージェントループ

```mermaid
sequenceDiagram
    actor User
    participant TS as Temporal Server
    participant AW as AgentWorkflow
    participant GC as generate_content<br/>(Activity)
    participant DT as dynamic_tool_activity<br/>(Activity)
    participant EXT as 外部API

    User->>TS: ワークフロー開始 (input)
    TS->>AW: AgentWorkflow.run(input) ※1回だけ
    Note over AW: contents = [user: input]

    loop ReAct ループ（ツールが不要になるまで）
        AW->>TS: execute_activity(generate_content) → 永続化
        TS->>GC: GeminiChatRequest(contents, tools)
        GC->>EXT: Gemini API
        EXT-->>GC: response
        GC-->>TS: GeminiChatResponse → 永続化
        TS-->>AW: result

        alt result.function_calls あり
            Note over AW: contents に model の raw_parts を追加

            AW->>TS: execute_activity("get_weather_alerts") → 永続化
            TS->>DT: dynamic_tool_activity (tool_name で dispatch)
            DT->>EXT: 外部API呼び出し
            EXT-->>DT: ツール結果
            DT-->>TS: result → 永続化
            TS-->>AW: tool_result

            Note over AW: contents に function_response を追加
            Note over AW: → 次のループへ（Gemini に結果を見せる）

        else result.function_calls なし
            AW-->>TS: result.text（最終回答）
            TS-->>User: 完了
        end
    end
```

## 耐障害性（クラッシュした場合）

```mermaid
sequenceDiagram
    participant TS as Temporal Server
    participant AW as AgentWorkflow

    Note over TS: イベント履歴（永続化済み）
    Note over TS: [1] user: input
    Note over TS: [2] generate_content 結果
    Note over TS: [3] get_weather_alerts 結果 ← ここでクラッシュ

    AW->>AW: プロセス再起動
    TS->>AW: イベント履歴を replay
    Note over AW: [1][2][3] はキャッシュから復元
    Note over AW: 次の execute_activity から再開
```

## 各コンポーネントの役割

| コンポーネント | 種類 | 呼ばれるタイミング | 副作用 |
|---|---|---|---|
| `AgentWorkflow` | Workflow | ユーザーがワークフロー開始時（1回） | なし（決定論的） |
| `generate_content` | Activity | ループの各ターン（必ず1回） | あり（Gemini API） |
| `dynamic_tool_activity` | Activity | Gemini がツール呼び出しを要求したときだけ | あり（外部API） |

> Workflow は副作用を持てない（replay されるため）。副作用は必ず Activity に委譲する。
