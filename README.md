# 音楽言語プレイグラウンド＋MIDIデバイス動作確認（統合版）

単一の `index.html` で、MIDIテスターと小さな音楽言語プレイグラウンドを1ページに統合したもの。

- 公開URL: https://kobashi.github.io/music-language-playground/
- 「MIDIに接続」で許可すると、実機メッセージ受信モニタ・鍵盤表示・受信ログ・チェックリストで信号を確認できる
- プレイグラウンド欄では文字パターン（`c5 e5 g5`、`[c4 e4 g4]` 和音、`c5*3` 繰り返し、`-` 休符）を8分音符で再生でき、「鍵盤入力を末尾に追加」をONにすると弾いた音名がパターン末尾に取り込まれる
- MIDI入力はテスター側の受信経路から `window.__onMidiNote(bytes)` フックでプレイグラウンドへ渡る。接続は1本に統一されており、プレイグラウンド単体の接続ボタンは無い
- Web MIDIはトップレベルページでのみ動作する。iframe埋め込み（MuseのSpace等）ではPermissions-Policyにより遮断されるため、GitHub Pagesで開くこと
- テスター側の「発音」をONにすると、鍵盤の音がプレイグラウンドと二重に鳴る

統合版は MIDIテスター（kobashi/midi-device-check）の `index.html` を土台に生成している。
