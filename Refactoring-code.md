# Gilded Rose Kata

The **Gilded Rose Kata** is a popular refactoring exercise designed to improve and extend existing code without changing its behavior. The challenge involves a shop (Gilded Rose) that sells various items, and each item degrades in quality over time according to specific rules.

### **Rules of Gilded Rose**
1. Each item has `SellIn` (days left to sell) and `Quality` (value).
2. Each day:
   - `SellIn` decreases by 1.
   - `Quality` decreases by 1 (unless specified otherwise).
   - Once `SellIn` is less than 0, `Quality` degrades twice as fast.
3. Some items have special rules:
   - **"Aged Brie"**: Increases in quality as it ages.
   - **"Backstage passes"**: Increases in quality as `SellIn` approaches, but drops to 0 after the event.
   - **"Sulfuras"**: A legendary item that never changes in quality or `SellIn`.
   - **Other items**: Follow the standard degradation rules.

---

## **C# Example: Initial (Unoptimized) Code**
This is the typical "legacy" code you need to refactor.

```csharp
public class Item
{
    public string Name { get; set; }
    public int SellIn { get; set; }
    public int Quality { get; set; }
}

public class GildedRose
{
    private IList<Item> Items;
    
    public GildedRose(IList<Item> items)
    {
        this.Items = items;
    }

    public void UpdateQuality()
    {
        foreach (var item in Items)
        {
            if (item.Name != "Aged Brie" && item.Name != "Backstage passes")
            {
                if (item.Quality > 0)
                {
                    if (item.Name != "Sulfuras")
                    {
                        item.Quality -= 1;
                    }
                }
            }
            else
            {
                if (item.Quality < 50)
                {
                    item.Quality += 1;
                    
                    if (item.Name == "Backstage passes")
                    {
                        if (item.SellIn < 11)
                        {
                            if (item.Quality < 50)
                            {
                                item.Quality += 1;
                            }
                        }

                        if (item.SellIn < 6)
                        {
                            if (item.Quality < 50)
                            {
                                item.Quality += 1;
                            }
                        }
                    }
                }
            }

            if (item.Name != "Sulfuras")
            {
                item.SellIn -= 1;
            }

            if (item.SellIn < 0)
            {
                if (item.Name != "Aged Brie")
                {
                    if (item.Name != "Backstage passes")
                    {
                        if (item.Quality > 0)
                        {
                            if (item.Name != "Sulfuras")
                            {
                                item.Quality -= 1;
                            }
                        }
                    }
                    else
                    {
                        item.Quality = 0;
                    }
                }
                else
                {
                    if (item.Quality < 50)
                    {
                        item.Quality += 1;
                    }
                }
            }
        }
    }
}
```

---

## **Refactored Code Using Strategy Pattern**
Instead of using multiple `if` statements, a better approach is to use **polymorphism**. Each item type will have its own class.

### **Step 1: Base Class**
```csharp
public abstract class ItemStrategy
{
    protected Item Item;

    protected ItemStrategy(Item item)
    {
        this.Item = item;
    }

    public abstract void UpdateQuality();
}
```

### **Step 2: Implementing Different Item Types**
```csharp
public class NormalItem : ItemStrategy
{
    public NormalItem(Item item) : base(item) { }

    public override void UpdateQuality()
    {
        Item.SellIn--;

        if (Item.Quality > 0)
        {
            Item.Quality--;
        }

        if (Item.SellIn < 0 && Item.Quality > 0)
        {
            Item.Quality--;
        }
    }
}

public class AgedBrie : ItemStrategy
{
    public AgedBrie(Item item) : base(item) { }

    public override void UpdateQuality()
    {
        Item.SellIn--;

        if (Item.Quality < 50)
        {
            Item.Quality++;
        }

        if (Item.SellIn < 0 && Item.Quality < 50)
        {
            Item.Quality++;
        }
    }
}

public class BackstagePass : ItemStrategy
{
    public BackstagePass(Item item) : base(item) { }

    public override void UpdateQuality()
    {
        Item.SellIn--;

        if (Item.Quality < 50)
        {
            Item.Quality++;

            if (Item.SellIn < 10) Item.Quality++;
            if (Item.SellIn < 5) Item.Quality++;
        }

        if (Item.SellIn < 0)
        {
            Item.Quality = 0;
        }
    }
}

public class Sulfuras : ItemStrategy
{
    public Sulfuras(Item item) : base(item) { }

    public override void UpdateQuality()
    {
        // Sulfuras never changes
    }
}
```

### **Step 3: Strategy Selection in GildedRose**
```csharp
public class GildedRose
{
    private IList<ItemStrategy> ItemStrategies;

    public GildedRose(IList<Item> items)
    {
        ItemStrategies = items.Select(CreateItemStrategy).ToList();
    }

    private ItemStrategy CreateItemStrategy(Item item)
    {
        return item.Name switch
        {
            "Aged Brie" => new AgedBrie(item),
            "Backstage passes" => new BackstagePass(item),
            "Sulfuras" => new Sulfuras(item),
            _ => new NormalItem(item)
        };
    }

    public void UpdateQuality()
    {
        foreach (var strategy in ItemStrategies)
        {
            strategy.UpdateQuality();
        }
    }
}
```

---

## **Advantages of This Refactoring**
1. **Readability**: Each item type has its own class, making it easier to understand.
2. **Extensibility**: Adding a new item type requires only a new class, without modifying existing logic.
3. **Maintainability**: Reduces complexity and avoids nested conditionals.

# **Tennis Kata in C#**
The **Tennis Kata** is a coding exercise that helps you practice handling business rules and refactoring. It involves simulating the scoring system of a tennis game, which has unique rules.

---

## **🎾 Tennis Scoring Rules**
1. Players start at **0 points**.
2. The scoring system follows:  
   - **0 points** → `"Love"`
   - **1 point** → `"Fifteen"`
   - **2 points** → `"Thirty"`
   - **3 points** → `"Forty"`
3. If both players have **40 points**, the score is `"Deuce"`.
4. If a player scores after `"Deuce"`, they get `"Advantage"`.
5. If a player with `"Advantage"` scores again, they win.
6. If the other player scores, it returns to `"Deuce"`.
7. A player wins if they lead by **at least two points**.

---

## **📝 Basic C# Implementation**
Here’s a simple way to implement the **Tennis Kata** in C#.

### **Step 1: Create a TennisGame Class**
```csharp
using System;

public class TennisGame
{
    private int player1Score = 0;
    private int player2Score = 0;
    private readonly string player1Name;
    private readonly string player2Name;

    public TennisGame(string player1, string player2)
    {
        this.player1Name = player1;
        this.player2Name = player2;
    }

    public void PlayerScores(string playerName)
    {
        if (playerName == player1Name)
            player1Score++;
        else if (playerName == player2Name)
            player2Score++;
    }

    public string GetScore()
    {
        if (player1Score == player2Score)
        {
            return player1Score >= 3 ? "Deuce" : $"{ScoreToString(player1Score)}-All";
        }

        if (player1Score >= 4 || player2Score >= 4)
        {
            int scoreDifference = player1Score - player2Score;
            if (scoreDifference == 1) return $"Advantage {player1Name}";
            if (scoreDifference == -1) return $"Advantage {player2Name}";
            if (scoreDifference >= 2) return $"{player1Name} Wins";
            if (scoreDifference <= -2) return $"{player2Name} Wins";
        }

        return $"{ScoreToString(player1Score)}-{ScoreToString(player2Score)}";
    }

    private string ScoreToString(int score)
    {
        return score switch
        {
            0 => "Love",
            1 => "Fifteen",
            2 => "Thirty",
            3 => "Forty",
            _ => throw new ArgumentOutOfRangeException(nameof(score), "Invalid score")
        };
    }
}
```

---

## **🎾 Example Usage**
```csharp
class Program
{
    static void Main()
    {
        TennisGame game = new TennisGame("Player1", "Player2");

        game.PlayerScores("Player1");
        Console.WriteLine(game.GetScore()); // Output: Fifteen-Love

        game.PlayerScores("Player2");
        Console.WriteLine(game.GetScore()); // Output: Fifteen-All

        game.PlayerScores("Player1");
        game.PlayerScores("Player1");
        Console.WriteLine(game.GetScore()); // Output: Forty-Fifteen

        game.PlayerScores("Player2");
        game.PlayerScores("Player2");
        Console.WriteLine(game.GetScore()); // Output: Deuce

        game.PlayerScores("Player1");
        Console.WriteLine(game.GetScore()); // Output: Advantage Player1

        game.PlayerScores("Player2");
        Console.WriteLine(game.GetScore()); // Output: Deuce

        game.PlayerScores("Player1");
        game.PlayerScores("Player1");
        Console.WriteLine(game.GetScore()); // Output: Player1 Wins
    }
}
```

---

## **✅ Why This Implementation Works Well**
1. **Handles all cases** (Love, Advantage, Deuce, Winning).
2. **Uses `switch` expressions** for clean score conversion.
3. **Readable & maintainable** code.

