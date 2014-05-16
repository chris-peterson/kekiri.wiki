##Advanced Topics

#### Using Complex Types
Here's a more complicated example that uses an approach to data driven tests with complex types. NOTE: Kekiri's `ExampleAttribute` doesn't support the same kind of string substiution with complex types as it does with the primitive types like the example above.

```c#
[Example(ShowdownScenarios.between_two_players_with_different_highcards)]
[Example(ShowdownScenarios.between_two_players_with_straight_and_flush)]
public class When_determining_the_outcome_of_a_showdown
{
    private readonly PokerShowdown Scenario;
    private int ActualWinner;

    public When_determining_the_outcome_of_a_showdown(ShowdownScenarios showdown)
    {
        Scenario = ShowdownScenarioFactory.Create[showdown].Invoke();
    }

    [When]
    public void When()
    {
        ActualWinner = Scenario.Game.Showdown(Scenario.Players);
    }

    [Then]
    public void Then_the_correct_player_wins()
    {
        Assert.AreEqual(Scenario.Winner, ActualWinner);
    }
}

public enum ShowdownScenarios
{
    between_two_players_with_different_highcards,
    between_two_players_with_straight_and_flush
}

static class ShowdownScenarioFactory
{
    public static readonly IDictionary<ShowdownScenarios, Func<PokerShowdown>> Create = new Dictionary<ShowdownScenarios, Func<PokerShowdown>>
    {
        {ShowdownScenarios.between_two_players_with_different_highcards, () => new BetweenTwoPlayersWithDifferentHighCards()},
        {ShowdownScenarios.between_two_players_with_straight_and_flush, () => new BetweenTwoPlayersWithStraightAndFlush()}
    };

}

sealed class BetweenTwoPlayersWithStraightAndFlush : PokerShowdown
{
    PokerGame PokerShowdown.Game
    {
        get { throw new NotImplementedException(); }
    }

    IEnumerable<PokerPlayer> PokerShowdown.Players
    {
        get { throw new NotImplementedException(); }
    }

    int PokerShowdown.Winner
    {
        get { throw new NotImplementedException(); }
    }
}

sealed class BetweenTwoPlayersWithDifferentHighCards : PokerShowdown
{
    PokerGame PokerShowdown.Game
    {
        get { throw new NotImplementedException(); }
    }

    IEnumerable<PokerPlayer> PokerShowdown.Players
    {
        get { throw new NotImplementedException(); }
    }

    int PokerShowdown.Winner
    {
        get { throw new NotImplementedException(); }
    }
}

interface PokerShowdown
{
    PokerGame Game { get; }
    IEnumerable<PokerPlayer> Players { get; }
    int Winner { get; }
}

sealed class PokerGame
{
    public int Showdown(IEnumerable<PokerPlayer> players)
    {
        throw new NotImplementedException();
    }
}

sealed class PokerPlayer
{
    public int Id { get; private set; }
}
```

####Migrating SpecFlow Tests
There is a Chocolatey tools package that can be used to convert from .feature to a simple NUnit **Test**.

`C:\> cinst Kekiri.Tools`