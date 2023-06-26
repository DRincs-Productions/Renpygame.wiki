***BUG***: [: blinking in RenpyGameByTimerForDraw in development](https://github.com/DRincs-Productions/Renpygame/issues/19)

---

`pygame.RenpyGameByTimerForDraw` is a simplified implementation of `pygame.RenpyGameByTimer` that allows you to use the pygame.draw functions without having major flashing.

```py
minigame = pygame.RenpyGameByTimerForDraw(
    update_process=snake_logic,
    event_lambda=game_event,
    delay=0.7,
)
```

The `pygame.RenpyGameByTimerForDraw` is similar to `pygame.RenpyGameByTimer` with exception of `is_full_redraw_lamda` parameter, that is ignored and not have a `first_step` parameter. So you must see the documentation of [`pygame.RenpyGameByTimer`](Minigame-with-a-render-loop) for more information.