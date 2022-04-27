### debounce

```js
  // 防抖功能函数，接受传参
    function debounce(cb, timer) {
      // 创建一个标记用来存放定时器的返回值
      let timeout = null;
      return function () {
        // 每次当用户点击/输入的时候，把前一个定时器清除
        clearTimeout(timeout);
        // 然后创建一个新的 setTimeout，
        // 这样就能保证点击按钮后的 interval 间隔内
        // 如果用户还点击了的话，就不会执行 fn 函数
        timeout = setTimeout(() => {
          cb.call(this, ...arguments);
        }, timer);
      };
    }

  // use
  document.addEventListener('mousemove', debounce(useMouseDown, 2000))
```

### throttle
```js
    // 节流函数体
    function throttle(cb, timer) {
      // 通过闭包保存一个标记
      let canRun = true;
      return function () {
        // 在函数开头判断标志是否为 true，不为 true 则中断函数
        if (!canRun) {
          return;
        }
        // 将 canRun 设置为 false，防止执行之前再被执行
        canRun = false;
        // 定时器
        setTimeout(() => {
          cb.call(this, ...arguments);
          // 执行完事件（比如调用完接口）之后，重新将这个标志设置为 true
          canRun = true;
        }, timer);
      };
    }

   // use
   btn.addEventListener('click',throttle(useLogs, 2000))
```