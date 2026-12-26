<!-- omit in toc -->
# Coding challenges

I'm a fan of coding challenges because they are:

- fun
- an exercise in problem solving by hand-coding
- a gateway into data structures and algorithms

<!-- omit in toc -->
## Table of contents

- [Algorithms / interview prep](#algorithms--interview-prep)
- [Holiday competitions](#holiday-competitions)
- [Miscellaneous challenges outside the holiday season](#miscellaneous-challenges-outside-the-holiday-season)
- [For a specific language](#for-a-specific-language)
- ["Build your own X"](#build-your-own-x)
- [Competitive programming](#competitive-programming)
- [Engineering-oriented challenges](#engineering-oriented-challenges)
- [Code golf](#code-golf)
- [Kata](#kata)
- [Programming games](#programming-games)

## Algorithms / interview prep

[LeetCode](https://leetcode.com/), [HackerRank](https://www.hackerrank.com/), and many more that are easy to find by looking up "DSA practice" or similar.

For LeetCode in particular, there are [many guides and problem sets](http://codeberg.org/fpsvogel/learn-cs#leetcode) to help you learn different types of problems.

## Holiday competitions

- [Advent of Code](https://adventofcode.com) and guides:
  - [524 stars](https://www.reddit.com/r/adventofcode/comments/1y6khlt/524_stars_a_categorization_and_megaguide/)
  - [In Review](https://github.com/maneatingape/aoc-in-review-archive/)
  - [mebeim's walkthroughs](https://github.com/mebeim/aoc) (partial; most of 2019–2023)
  - [@xavdid does Advent of Code](https://advent-of-code.xavd.id/) (partial; most of 2024)
- [Everybody Codes](https://everybody.codes)
- [Advent of JS](https://www.adventofjs.com)
- [Advent of SQL](https://adventofsql.com)
- [easters.dev](https://easters.dev/)

## Miscellaneous challenges outside the holiday season

- [rendezvous with cassidoo](https://buttondown.com/cassidoo/archive) newsletter weekly interview question
- [Codewars](https://www.codewars.com/)
- [hackattic](https://hackattic.com/challenges)
- [Systems Check](https://systemscheck.dev)
- [Synacor challenge](https://github.com/Aneurysm9/vm_challenge)

## For a specific language

For example:

- [Exercism](https://exercism.org/tracks) (many languages)
- Ruby:
  - [Ruby Koans](https://koans.idogawa.com/)
  - [Ruby coding challenges](https://github.com/Arrowsome/ruby-coding-challenges)
- TypeScript:
  - [Type Challenges](https://tsch.js.org/)
  - [TypeHero](https://typehero.dev/)
  - Type \| Treat ([2020](https://dev.to/typescript/type-treat-challenge-1-829), [2021](https://devblogs.microsoft.com/typescript/type-treat-2021-day-1/))
- C:
  - [Ceilings](https://codeberg.org/pinjontall94/ceilings)
  - [C-lings](https://github.com/a-hariti/clings)
  - [CS50 problem sets (1-5)](https://cs50.harvard.edu/x/2024/psets/) and solutions: [1](https://github.com/BogdanOtava/CS50x), [2](https://github.com/kylekce/CS50x-2023), [3](https://github.com/VerisimilitudeX/CS50), [4](https://github.com/gionet/CS50-2023), [5](https://github.com/yasingunay/CS50x), [6](https://github.com/csfive/CS50x), [7](https://github.com/evieran/CS50-Solutions), [8](https://github.com/Aadv1k/cs50/tree/master/Introduction_To_Computer_Science), [9](https://github.com/uxdruh/cs50x-2024), [10](https://github.com/vncsmnl/CS50X)
  - [Advent of Code CLI/runner written in C](https://github.com/breakthatbass/eggnog); I can't find any repos with solutions for all years, but probably there are repos with solutions for a specific year.
- Rust:
  - [Rustlings](https://rustlings.rust-lang.org)
  - [Rust Exercises](https://rust-exercises.com)
  - [Rust By Practice](https://practice-rust.beatai.org)

## "Build your own X"

This is not an exhaustive list: the language-specific sections contain only resources that aren't already included in the huge lists.

- [Build Your Own X From Scratch](https://build-your-own.org/) series
- [500 Lines or Less](https://aosabook.org/en/#500lines)
- Huge lists:
  - [Build your own X](https://github.com/codecrafters-io/build-your-own-x)
  - [Project-based learning](https://github.com/practical-tutorials/project-based-learning)
- Ruby:
  - [Build a Database Server](https://technicaldeft.com/build-a-database-server)
  - [Rebuilding HTTP](https://noahgibbs.gumroad.com/l/rebuilding_http)
  - [Building Git](https://shop.jcoglan.com/building-git/)
- C:
  - [Text adventure](https://helderman.github.io/htpataic/htpataic01.html), see also [Knuth's C port of Colossal Cave Adventure](http://www.literateprogramming.com/adventure.pdf)
  - [C compiler](https://nostarch.com/writing-c-compiler)
  - [Writing a Simple Garbage Collector in C](https://maplant.com/2020-04-25-Writing-a-Simple-Garbage-Collector-in-C.html)

<!-- Redis in Ruby: [Build Redis from scratch](https://www.build-redis-from-scratch.dev), [Build Your Own Fast, Persistent KV Store](https://dineshgowda.com/posts/build-your-own-persistent-kv-store/), [Build Your Own Redis (incomplete)](https://rohitpaulk.com/articles/redis-0), [Rebuilding Redis in Ruby (incomplete)](https://redis.pjam.me/) -->

<!-- HTTP in Ruby: [Ruby HTTP server from the ground up](https://www.dmitry-ishkov.com/2021/07/ruby-http-server-from-ground-up.html), [Building a simple websockets server from scratch in Ruby](https://www.honeybadger.io/blog/building-a-simple-websockets-server-from-scratch-in-ruby/), [How to Build a Web App with and without Rails Libraries](https://shopify.engineering/building-web-app-ruby-rails), [a Reddit discussion with helpful comments](https://www.reddit.com/r/ruby/comments/vfc02l/newb_here_have_you_written_your_own_web_server) -->

<!-- References for a possible "build your own Sidekiq":
- [How Sidekiq Works](https://www.mikeperham.com/how-sidekiq-works/)
- Redis-backed: [Resque](https://github.com/resque/resque), [Workerholic](https://github.com/workerholic/workerholic)
- DB-backed: [SolidQueue](https://github.com/rails/solid_queue), [GoodJob](https://github.com/bensheldon/good_job), [DelayedJob](https://github.com/collectiveidea/delayed_job) (or [Delayed](https://github.com/betterment/delayed)), [Que](https://github.com/que-rb/que), [RocketJob](https://github.com/reidmorrison/rocketjob)
- other: [Sucker Punch](https://github.com/brandonhilkert/sucker_punch) is built on [Concurrent Ruby](https://github.com/ruby-concurrency/concurrent-ruby)
-->

## Competitive programming

Some good beginner guides on Reddit: [1](https://www.reddit.com/r/csMajors/comments/z4qjzx/a_guide_to_competitive_programming/), [2](https://www.reddit.com/r/Btechtards/comments/1dv6ttx/competitive_programming_resources_that_i_found/), [2.1](https://www.reddit.com/r/Btechtards/comments/1dwnioy/competitive_programming_resources_and_advice_part/)

See also: [DSA learning resources](https://codeberg.org/fpsvogel/learn-cs#data-structures-and-algorithms).

- [Codeforces](https://codeforces.com)
- [DMOJ](https://dmoj.ca)
- [POJ](http://poj.org)
- [SPOJ](https://spoj.com)
- [UVa](https://onlinejudge.org)
- [Kattis](https://open.kattis.com/)
- [AtCoder](https://atcoder.jp/contests/archive?category=0&keyword=beginner+contest) starting with beginner contest 042 (earlier ones are in Japanese)
- [CSES](https://cses.fi/problemset/)
- [USACO Guide](https://usaco.guide/dashboard) and [resources](https://usaco.guide/general/resources-cp)

## Engineering-oriented challenges

- [Fly.io Gossip Glomers](https://fly.io/dist-sys/) distributed systems challenges
- [Google Hashcode](https://github.com/pierreavn/google-hashcode-archive)

## Code golf

- [code.golf](https://code.golf/)
- [Code Golf Stack Exchange](https://codegolf.stackexchange.com/)
- [CodinGame - Clash of Code](https://www.codingame.com/multiplayer/clashofcode)

## Kata

Not as popular as they once were, but still may be worth checking out.

- [Awesome Katas](https://github.com/gamontal/awesome-katas)
- [Emily Bache's repos](https://github.com/emilybache/)
- [Kata-Log](https://kata-log.rocks/tdd)
- [TDD Buddy](https://tddbuddy.com/katas.html)
- [cyber-dojo](https://cyber-dojo.org)
- [CodeKata](http://codekata.com/)
- [Coding Dojo](https://codingdojo.org/kata/)
- [Clean Code Developer School](https://ccd-school.de/coding-dojo/)

## Programming games

- Language-agnostic:
  - [Battlesnake](https://play.battlesnake.com/)
  - [SpaceTraders](https://spacetraders.io/)
  - [Artifacts](https://artifactsmmo.com/)
  - [CodinGame](https://www.codingame.com)
- Ruby:
  - [Ruby Warrior](https://github.com/ryanb/ruby-warrior) (there's also [a browser version](https://palkan.github.io/ruby-warrior/), though debugging is harder there)
  - [SC2AI](https://sc2ai.pages.dev/)
- JS:
  - [Screeps](https://screeps.com/)
  - [Untrusted](https://untrustedgame.com/)
  - [BitBurner](https://bitburner-official.github.io/)
  - [Elevator Saga](https://play.elevatorsaga.com/)
- Own language:
  - [Swarm](https://swarm-game.github.io/)
- CSS games: there are a ton of these for some reason
  - [CSS Diner](https://flukeout.github.io/)
  - [CSSBattle](https://cssbattle.dev/)
  - [Flex Box Adventure](https://codingfantasy.com/games/flexboxadventure)
  - [Flexbox Defense](http://www.flexboxdefense.com/)
  - [Flexbox Froggy](https://flexboxfroggy.com/)
  - [Flexbox Zombies](https://flexboxzombies.com/)
  - [Grid Attack](https://codingfantasy.com/games/css-grid-attack)
  - [Grid Critters](https://gridcritters.com/)
  - [Grid Garden](https://cssgridgarden.com/)
