Welcome to the parconc-examples wiki!
```llvm
declare void @printInt(i32 %x)
declare void @printDouble(double %x)
declare void @printString(i8* %s)
declare i32 @readInt()
declare double @readDouble()
declare i8* @calloc(i32 %x, i32 %y)



define i32 @fun({i32, [0 x i32]}* %fun.a1) {
entry:
 ; kk = new int[len(a)]
 ; new int[len(a)]
  %0 = getelementptr {i32, [0 x i32]}, {i32, [0 x i32]}* %fun.a1, i32 0,i32 0
  %1 = load i32, i32* %0
 ; get size of int
  %2 = getelementptr i32, i32* null, i32 0
  %3 = ptrtoint i32*%2 to i32
  %4 = call i8* @calloc(i32 %1,i32 %3)
  %5 = bitcast i8* %4 to {i32, [0 x i32]}*
  %6 = getelementptr {i32, [0 x i32]}, {i32, [0 x i32]}* %5, i32 0,i32 0
  store i32 %1, i32* %6
 ; new int[len(a)]
  %7 = getelementptr {i32, [0 x i32]}, {i32, [0 x i32]}* %fun.a1, i32 0,i32 0
  %8 = load i32, i32* %7
 ; get size of int
  %9 = getelementptr i32, i32* null, i32 0
  %10 = ptrtoint i32*%9 to i32
  %11 = call i8* @calloc(i32 %8,i32 %10)
  %12 = bitcast i8* %11 to {i32, [0 x i32]}*
  %13 = getelementptr {i32, [0 x i32]}, {i32, [0 x i32]}* %12, i32 0,i32 0
  store i32 %8, i32* %13
  %14 = add i32 0, 0
  ret i32 %14
}

define i32 @main() {
entry:
 ; a = new int[6]
 ; new int[6]
  %0 = add i32 0, 6
 ; get size of int
  %1 = getelementptr i32, i32* null, i32 0
  %2 = ptrtoint i32*%1 to i32
  %3 = call i8* @calloc(i32 %0,i32 %2)
  %4 = bitcast i8* %3 to {i32, [0 x i32]}*
  %5 = getelementptr {i32, [0 x i32]}, {i32, [0 x i32]}* %4, i32 0,i32 0
  store i32 %0, i32* %5
 ; new int[6]
  %6 = add i32 0, 6
 ; get size of int
  %7 = getelementptr i32, i32* null, i32 0
  %8 = ptrtoint i32*%7 to i32
  %9 = call i8* @calloc(i32 %6,i32 %8)
  %10 = bitcast i8* %9 to {i32, [0 x i32]}*
  %11 = getelementptr {i32, [0 x i32]}, {i32, [0 x i32]}* %10, i32 0,i32 0
  store i32 %6, i32* %11
 ; t = fun(a)
  %12 = call i32 @fun({i32, [0 x i32]}* %10)
  %main.t1 = alloca i32
  store i32 %12, i32* %main.t1
 ; i = 0
  %13 = add i32 0, 0
  %main.i1 = alloca i32
  store i32 %13, i32* %main.i1
 ; while loop
  br label %l1
l1:
  %14 = load i32, i32* %main.i1
  %15 = add i32 0, 6
  %16 = icmp slt i32 %14, %15
  br i1 %16, label %l2, label %l3
l2:
 ; a[i]
 ; index a [i]
  %17 = load i32, i32* %main.i1
  %18 = getelementptr {i32, [0 x i32]}, {i32, [0 x i32]}* %10, i32 0,i32 1,i32 %17
  %19 = load i32, i32* %18
  call void @printInt(i32 %19)
  %20 = load i32, i32* %main.i1
  %21 = add i32 %20, 1
  store i32 %21, i32* %main.i1
  br label %l1
l3:
  %22 = add i32 0, 0
  ret i32 %22
}
```
