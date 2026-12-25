---
sidebar_position: 4
---
# 場景3：App & 徽章 Logo

Logo 篇比較長，所以拆成兩章介紹。

## App Logo

其實 App Logo 可以使用前一章提到的品牌 Logo，加上一個矩形邊框就 OK 了，用 Figma 幾步就能完成 😂，但如果你實在不想用 Figma ，也可以用 Midjourney 生成。

不放看看你手機上的 App，想想 App Logo Prompt 應該怎麼寫？

我用前一章的案例，寫了兩個 prompt ，輸出的結果如下：

關鍵是：

1. Logo 型別：mobile app logo
2. Logo 圖形描述：
   1. iOS 的都是圓角矩形：squared with round edges
   2. Logo 圖形描述，比如 an icon for a Instant Noodles company
3. 風格：
   1. 延續使用上一章提到的方法即可，我這加了個 pop art

```other
squared with round edges mobile app logo, an icon for a Instant Noodles company, pop art
```

另外我發現在 Logo 圖形描述前加 an icon for ，生成的 Logo 會更符合預期一些，右邊是加了 an icon for ，左邊是沒有加的：

![MJ033.png](https://res.craft.do/user/full/d845172f-becd-4255-bf79-d722098b2d83/doc/15EA26B6-9B49-4076-B8D8-DFE53ABD52C8/1610EF82-EC57-451C-A93D-A54CA437D10C_2/Az4dzfEqVMpEgbKbPaD6lF15wHxFk9E80R8btxZCDvkz/MJ033.png)

另外，Logo 圖案是 Graphic 、Lettermark 還有 Geometric 的，會更符合預期：

![MJ035.png](https://res.craft.do/user/full/d845172f-becd-4255-bf79-d722098b2d83/doc/15EA26B6-9B49-4076-B8D8-DFE53ABD52C8/A606F489-82E0-4768-88E4-B7F3F88C4EA6_2/u5xQLTtDTHx8vVZYbSqoyaE6HRfCZbEk3Ag23V6fWlYz/MJ035.png)

## 技巧五：增加風格——藝術家

> 因為篇幅的原因，本教學課程不會介紹特別多的風格，我會在我的[小紅書帳號](https://www.xiaohongshu.com/user/profile/6073d38d00000000010068a6?xhsshare=CopyLink&appuid=6073d38d00000000010068a6&apptime=1679646639)上更新。感興趣的朋友可以去關注下。

前一章介紹了增加藝術運動，從而使得生成的圖片更加特別，本章再教大家一個方法，是增加藝術家的名字。
首先需要注意，Midjourney 支援大部分的藝術運動，但在藝術家的支援上，相對來說比較少，經過網友們的不懈努力，截止到 3 月 31 日，V4 已知支援的藝術家有 2000 多位，V5 有 100 多位。
其中在榜的 Logo 設計師，只有 [Paul Rand](https://zh.wikipedia.org/zh-tw/%E4%BF%9D%E7%BD%97%C2%B7%E5%85%B0%E5%BE%B7) 和 [Saul Bass](https://zh.wikipedia.org/zh-tw/%E7%B4%A2%E7%88%BE%C2%B7%E5%B7%B4%E6%96%AF)，Paul 是 IBM、英孚、NeXT logo 的設計師，Saul 是美國聯合航空、AT&T logo 的設計師。
使用方法很簡單，在 prompt 最後加上 by Paul Rand 即可：

```other
letter A logo, lettermark, typography, vector simple, by Paul Rand
```

當然也不是說只能加 Logo 設計師，加上沒有設計過 Logo 的設計師名字，也很有意思。比如右邊四張圖我加的就是 Piet Cornelies Mondrian，第三張 logo 有 Composition II in Red, Blue, and Yellow 那味了。左邊四張則是 Paul 的，第二張紅色框加黑色 A，有他的經典眼鏡 logo 那味，非常喜歡：

![MJ036.png](https://res.craft.do/user/full/d845172f-becd-4255-bf79-d722098b2d83/doc/15EA26B6-9B49-4076-B8D8-DFE53ABD52C8/AE2B3E95-3FE1-4CB9-9222-F900DCE1A3F0_2/AR2GvKhOOgxDVa6nFmWZMoMdbfmYEXZPjXqUmpW3jpsz/MJ036.png)

最後需要注意，增加藝術家名，有可能出現以下情況：

1. 多長圖的風格都很像：這是因為某些藝術家有非常強烈的標誌性風格，比如我很喜歡的 Piet Mondrian，你用他的名字，會發現可能生成的很多張圖都是 Composition II in Red, Blue, and Yellow 的風格。
2. 生成的圖看上去不太像該藝術家的風格：我自己測試，發現有兩種可能，一種是模型並沒有學習這個藝術家的作品（特別新的藝術家我感覺一般都不會收錄），另一種可能是你的 prompt 裡的一些詞，跟該藝術家的風格有衝突，比如用了達芬奇 Leonardo da Vinci，但主體是個日本二次元小姑娘。

PS：在本教學課程裡的 Artist List 可以看到我比較喜歡的藝術家。

## 徽章 Logo

學校的校徽就是典型的徽章 Logo，使用方法也非常簡單，只需要調整 Logo 型別為emblem 就可以，另外，跟徽章很搭的風格是 Vintage，兩個都加上後 prompt 是這樣的：

```other
emblem for a Instant Noodles company, vintage, simple minimal
```

右邊四個是加了 vintage 的，是不是很復古，我非常喜歡：

![MJ037.png](https://res.craft.do/user/full/d845172f-becd-4255-bf79-d722098b2d83/doc/15EA26B6-9B49-4076-B8D8-DFE53ABD52C8/68B3BBA8-FAC1-4994-B817-D73FE4048645_2/UvFniyS7yKw7I4ExtcabXXQkpi6MU82QffYk1UOSUeoz/MJ037.png)

## 技巧六：善用 no 參數，去掉不想要的元素

在徽章 Logo 的案例裡，你應該還看過單色的徽章，比如校徽。但 Midjourney 有個習慣就是傾向於生成複雜的內容，生成單色內容，你可以在 prompt 里加入顏色，背景等等詞，讓其變得簡潔。

還有一個技巧是用 no 參數。比如我想製作一個單色校徽，校徽主體是一本書，同時因為 Midjourney 對文字不是很擅長，我還要去掉 text。以下是我的 prompt，我在最後加了 no realistic color（沒有顏色）text（字）。

```other
emblem for a university with large book, vintage --no realistic color text
```

然後我把上面那個 Instant Noodles company 的 prompt 也加了 no text，最後生成的兩組圖片是這樣的（最後需要注意，no 參數在 logo 裡使用時，no text 有的時候會失效，但如果你去掉 — 直接輸入 no text 就會生效，很神秘，估計是個 bug）：

![MJ038.png](https://res.craft.do/user/full/d845172f-becd-4255-bf79-d722098b2d83/doc/15EA26B6-9B49-4076-B8D8-DFE53ABD52C8/3BBFDC1C-3C18-4C91-8D74-FC2904B7665F_2/XYuI28qn00QDz7HxOwmHoRkRRZQRrC1jwNtRytEmvssz/MJ038.png)

