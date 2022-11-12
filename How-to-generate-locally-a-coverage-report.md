## Installing

```
dart pub global activate coverage
```

## Usage

```
dart pub global run coverage:test_with_coverage
```

## Viewing the coverage report as HTML pages

```
brew install lcov # only for the first time when using macOS
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```

## VS Code extensions for viewing the coverage report

- [Flutter Coverage](https://marketplace.visualstudio.com/items?itemName=Flutterando.flutter-coverage) (it seems not to work perfectly with a Dart project)
- [Coverage Gutters](https://marketplace.visualstudio.com/items?itemName=ryanluker.vscode-coverage-gutters)


## References

- https://pub.dev/packages/coverage
- https://codewithandrea.com/articles/flutter-test-coverage/