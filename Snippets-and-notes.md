## View ball positions

This can be used to dump the ball positions:

```c 
  uint32_t* _active_ball_count = 0x100388774;
  uint32_t* _active_ball_table = 0x100388780;
  typedef float V __attribute__ ((vector_size (16)));
  V(*get_ball_centre_position)(int i) = 0x1000c16ac;
  printf("%d balls\n", *_active_ball_count);
  for(int i = 0; i < *_active_ball_count; i++) {
    int i_ball = _active_ball_table[i];
    V v = get_ball_centre_position(i_ball); // Only .xy is valid
    printf("%d. [%d] %f %f %f %f\n", i, i_ball, v[0], v[1], v[2], v[3]); 
    int* ball_loc = 0x1003887c0 + i_ball * 0x8C; // Extracted from get_ball_centre_position
    printf("    %d %d %d\n", ball_loc[0], ball_loc[1], ball_loc[2]);
  }
```