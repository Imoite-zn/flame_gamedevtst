<!-- import 'dart:async';

import 'package:flame/components.dart';
import 'package:flame/parallax.dart';
import 'package:flutter/material.dart';

class BackgroundTile extends ParallaxComponent {
  final String color;
  static const double scrollSpeed = 40;

  BackgroundTile({
    this.color = 'Gray',
    Vector2? position,
  }) : super(position: position ?? Vector2.zero());

  @override
  FutureOr<void> onLoad() async {
    priority = -10;
    size = Vector2.all(64);
    
    parallax = await game.loadParallax(
      [ParallaxImageData('Background/$color.png')],
      baseVelocity: Vector2(0, -scrollSpeed),
      repeat: ImageRepeat.repeat,
      fill: LayerFill.none,
    );
    
    return super.onLoad();
  }
} -->