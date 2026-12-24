{:title "TDD 不會替你分開 policy 與 mechanism"
 :layout :post
 :date "2026-12-24"
 :tags ["clojure" "ai-agents" "skills" "TDD"]}

> 有一種耦合，即使你寫了滿滿的單元測試與整合測試，往往還是看不出來。

大約在生成式 AI 出現的兩三年前，我曾經在台灣的一個社群平台上，看到有人發表了一個尖銳的言論。他說：

> 我才不相信 TDD 真的可行。TDD 要有時間寫測試啊，問題是哪一家公司會給你足夠時間寫測試？我從來沒有認識任何一位工程師真的實踐 TDD 的。

他的言論很激進，然而，回覆他的留言裡，居然沒有一個人說：「有啊，我每天貫徹 TDD。」

我回應了他：「我用 Clojure 寫程式，用的是 Interactive Development，所以我寫的每一個函式全部都測過。我確實沒有寫所有的測試，但是，我測過我寫的每一個函式。」

## 沒有時間寫測試

幾年過去了，「沒有時間寫測試」這個理由，差不多是消失了，因為現在寫測試的是 AI agent 。

最近我常用一個 Clojure 方言，叫 [Jolt-lang](https://jolt-lang.net/) 。研究 Jolt-lang 的時候，我發現作者 Dmitri 也有使用 [Superpowers](https://github.com/obra/superpowers) ，我自己也是。老實說，我覺得 Superpowers 真的蠻棒的，一方面它幫助你做 Spec-Driven Development，另一方面也幫你貫徹 TDD。

一旦貫徹 TDD 之後，很多時候，副作用跟純函數的解耦就自然生成了。畢竟，即使對 AI 來講，要寫出良好的測試，最容易的方法，就是把副作用跟純函數解耦開來。也因此，強制執行 TDD 這個指令，某種程度就會引導出解耦的設計。

過去我總覺得，這種與副作用解耦是寫 Clojure 或是其它 FP 語言的人相對容易掌握的技巧。現在換成別的程式語言，叫 AI agent 照著 TDD 做，應該也做得不錯了吧？

那還缺什麼？

## mechanism vs policy

過去我還在為 Arne Brasseur 工作時，他做 code review 會動手改個幾筆，有時候邊改會邊說：「這個部分是 policy ，不要把它跟 mechanism 放在一起。」類似的事，發生了兩三次。

Arne 發表過很多 Clojure 的 library ，而且他總是邊做軟體，就邊生出 library 來。我大概可以感受到，library 的寫法是另一個世界的開發技巧，只是我不得其門而入。後來，他把 policy 與 mechanism 的概念寫成了[一篇文章](https://lambdaisland.com/blog/2022-03-10-mechanism-vs-policy)，我讀了兩三遍，也接受他的論點。

然而，說來很恥，道理我接受了，也被當面教了兩三次了，但是，自己寫程式的時候，我有時候就是看不出來哪裡是 policy 。

看不出來也就算了，麻煩的是，另一邊的訊號很明顯。要把 policy 挑出來，函式就要多收幾個參數，介面立刻就變得比較複雜，怎麼看都不像《[A Philosophy of Software Design](https://www.amazon.com/Philosophy-Software-Design-John-Ousterhout/dp/1732102201)》一書講的 deep module 。借用 Rich Hickey 在 [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/) 裡的區分，寫得不 easy ，我馬上就會發現；policy 混進去了 (也就是不 simple)，我卻毫無感覺。

一直到我用 Claude Code 做了一個 [`/clj-refactor`](https://github.com/humorless/clj-native-agent/tree/main/skills/clj-refactor) ，用它來批改我的程式碼，它給我的建議，居然跟 Arne 昔日給的長得超像。透過 LLM，我反而比較容易判斷什麼是 policy 了。

以下是我透過 LLM 批改自己的程式碼之後，得到的心得，希望對理解 policy 有困難的人有點幫助。

## 主觀與客觀

那到底什麼是 policy 呢？我喜歡用比較白話的詞來代替：mechanism 是**客觀**的部分，policy 是**主觀**的部分。

舉一個簡化過的例子，下面這段是呼叫 LLM 的程式碼：

```clojure
(defn call-llm [user-message]
  (post "/v1/messages"
        {:model "model-a"
         :max_tokens 1000
         :messages [{:role "user" :content user-message}]}))
```

怎麼呼叫 API ，是客觀的，每個人來寫都差不多。用哪一個 model、最多給它幾個 token，則是主觀的，下個月就可能有人想改。分開之後，會變成這樣子：

```clojure
;; mechanism：只知道怎麼呼叫 API
(defn call-llm [{:keys [model max-tokens messages]}]
  (post "/v1/messages"
        {:model model
         :max_tokens max-tokens
         :messages messages}))

;; policy：意見都放在這裡
(defn summarize [text]
  (call-llm {:model "model-a"
             :max-tokens 1000
             :messages [{:role "user"
                         :content (str "Summarize: " text)}]}))
```

`call-llm` 的介面確實變複雜了，然而，上面那一層的 `summarize` ，還是只收一個 `text` 。簡單的介面並沒有不見，只是往上移了一層。

「主觀」這個詞也有缺點，容易讓人以為是個人偏好。所以，真的要判斷時，我會問自己一個問題：

> 說得出誰會想改它、為什麼要改嗎？

說得出來，就是 policy 。說不出來，就先不要理它。

《A Philosophy of Software Design》裡也有很接近的講法。書中有一個 red flag 叫做 Special-General Mixture ，意思是通用的機制裡，混進了某個用途專屬的程式碼。作者拿編輯器的 undo 功能當例子時，甚至直接用了 policy 這個詞：哪些動作要合併成一次 undo ，這個 policy 由上層的使用者介面決定，底下的 undo 機制不需要知道。

## 光有 skill 還不夠

做出 `/clj-refactor` 之後，我心滿意足了一陣子。我的想法是，開發軟體時，定期叫 AI 用這個 skill 去掃一下程式碼，把該解耦的地方解耦出來，應該也就蠻不錯的了。畢竟，這種解耦如果沒有做好，一方面日後難以抽取 library ，更糟的是，整個系統有時候會往錯誤的方向生長，愈長就愈抽不出 library 。

但是，不久之後，我又覺得這樣子還是不對，因為需要人介入的程度太高了。

policy 與 mechanism 的分離，並不會自動被 TDD 帶來。副作用沒有分開的話，測試會很難寫，寫的人很快就會發現；policy 沒有分開的話，測試反而更好寫，因為要準備的參數變少了。既然測試不會提醒我，那我就只能等到 code review 的時候才去檢查。問題是，我不能確保自己總是會去 review 。說老實話，我現在 review code 的比例只佔 AI 生成的一小部分。

## 一環扣著一環

前一陣子，我對 Superpowers 做了一些研究，進去看它大概是怎麼運作的，發覺它不單純只是一堆 skill ，本質上是一個流程搭配 skill ，而且那個流程是一環扣著一環：brainstorming 做完設計，就會去叫 writing-plans 來寫計畫；計畫寫好了，再交給負責執行的 skill ；執行的過程裡，又會去載入 TDD 與 code review 。

考慮 LLM 運作的方式，就會知道流程非常重要。LLM 前面輸出的 token ，會變成 context 的一部分，進而改變後面生成 token 的機率。先把設計想清楚、寫下來，後面寫出來的程式碼就會不一樣。很多人嫌 Superpowers 燒 token ，我倒覺得，多花的 token 可以換得品質，道理就在這裡，某種程度很像是把 chain of thought 放大到整個開發流程。

可惜的是，這個流程裡，沒有任何一環會去叫 `/clj-refactor` 。

## 直接做進流程裡

那能不能把 policy 與 mechanism 的分離，直接做進 Superpowers 的流程裡呢？這樣子最省事。

我做了一點 research ，發覺 Superpowers 把自己定位成通用的 workflow ，對於修改 skill 的內容，[門檻訂得非常高](https://github.com/obra/superpowers/blob/main/AGENTS.md)，要有充分的評測證據，證明改了真的比較好。我可以理解，畢竟它要照顧所有的使用者。我也發現，想要修改 Superpowers 的人不只我一個，官方還開了[一個 issue](https://github.com/obra/superpowers/issues/2398)，把各種客製化的需求集中在一起討論，我也去留了言。

試了幾個不同的想法之後，我做出了 [skill-patch](https://github.com/humorless/skill-patch) 。它不會動到 Superpowers 的檔案，而是在 skill 載入的時候，才把我寫的補丁加進去。某種程度，我就是為了要把 policy 與 mechanism 的分離做進 Superpowers ，才做出 skill-patch 的。

![skill-patch 的原理：skill 載入時，才把補丁加進去](../img/skill-patch-flow.png)

打上補丁之後，流程裡的每一環，都會多做一點事：

- 設計時，先問清楚哪些決定日後會改、誰會改、為什麼要改。
- 寫計畫時，要求 mechanism 用參數來接收 policy 。
- 寫測試時，故意不用正式環境的值。
- code review 時，再檢查一次有沒有 policy 混進了 mechanism 。

其中，寫測試的那一環，我覺得最有意思。比方說，正式環境是重試 3 次，就用 2 次跟 5 次來測：

```clojure
(deftest retry-gives-up-test
  (doseq [n [2 5]]                      ; 正式環境是 3，故意不用
    (let [calls       (atom 0)
          always-fail (fn []
                        (swap! calls inc)
                        (throw (ex-info "fail" {})))]
      (is (thrown? Exception (retry {:max-attempts n} always-fail)))
      (is (= n @calls)))))
```

這樣子一來，誰要是把 3 寫死在 `retry` 裡，測試立刻就會失敗。至於正式環境的 3 ，就放在呼叫 `retry` 的那一層。

那到底有沒有用呢？我拿一個小的 todo app 做了[對照實驗](https://github.com/humorless/skill-patch/blob/main/trials/policy/RESULTS.md)：程式寫完之後，故意把裡頭的數量上限寫死，看測試抓不抓得到。沒有補丁的 3 次，都沒有抓到；有補丁的 3 次，都抓到了。當然，每組只跑 3 次，有補丁的那一組，規格裡還多了一張 policy 的表格，算不上嚴謹，但方向是清楚的。

本來 TDD 不會提醒的事，換一個寫法，它就會提醒了。

## 工商時間

skill-patch 目前有兩個版本：

- [skill-patch](https://github.com/humorless/skill-patch) ：給 Claude Code 使用。
- [kmet-skill-patch](https://github.com/humorless/kmet-skill-patch) ：給 [kmet](https://github.com/kmetia/kmet-agent) 使用，kmet 是用 Clojure 寫成的 coding agent 。

裝了之後，有兩種用途。

第一種，是把它當成 utility 。看你想要 patch 哪一家的 skill ，就寫一個小小的 Markdown 檔，可以增加、替換或是刪除 skill 裡的文字。不需要 fork ，原本的 skill 也可以照常升級。

第二種，是直接使用附贈的 example ，也就是本文談的 `policy-mechanism` ，讓 Superpowers 在每一環都記得要分開 policy 與 mechanism 。它預設不會啟用，以 Claude Code 來說，要多打最後一行指令：

```text
/plugin marketplace add humorless/skill-patch
/plugin install skill-patch@skill-patch
/skill-patch add policy-mechanism
```

kmet 的安裝方式不太一樣，請參考它的 [README](https://github.com/humorless/kmet-skill-patch#install) 。

讀者如果也有一直很想修改的 skill ，歡迎裝來用看看。

用過之後，也很歡迎給我 feedback 。無論是 skill-patch 哪裡不好用，或是你對 policy 與 mechanism 的分離有不同的看法，都可以到 [GitHub issues](https://github.com/humorless/skill-patch/issues) 留言。
