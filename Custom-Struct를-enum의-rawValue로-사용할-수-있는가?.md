enum의 rawValue로는 Int, String, Float만 가능하다.
따라서 불가하지만 마치 사용하는 것처럼  구현할 수 있다.
Custom Struct에 ExpressibleByStringLiteral을 채택한다면..

ref: https://swiftwithsadiq.wordpress.com/2017/08/21/custom-types-as-raw-value-for-enum-in-swift/