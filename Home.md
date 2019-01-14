# Roadmap

- Test: test refactoring
- Deprecation + New Feature: deprecate tagged unions in favour of union (getTaggedUnion => Either<Union, [Index, Union]>
- Deprecation + New Feature: deprecate Type in favour of Codec (type parameters required, this.decode = this.decode.bind(this))
- Deprecation + New Feature: deprecate RecursiveType in favour of `LazyType`
- New Feature: introduce DecodeError (error refactoring)
- New Feature: allow for custom messages?
- Idea: refinements as branded types?

