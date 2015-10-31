
## 参数
```js
lrz(file, [options]);
```

* `file` 通过 `input:file` 得到的文件，或者直接传入图片路径

* `[options]` 这个参数允许忽略
  * `options.width {Number}` 图片最大不超过的宽度，默认为原图宽度，高度不设时会适应宽度。
  * `options.height {Number}` 同上
  * `options.quality {Number}` 图片压缩质量，取值 0 - 1，默认为0.7
  * `fieldName {String}` 后端接收的字段名，默认：file

## 返回结果
返回值是一个`promise`对象

* `then(formData, rst)`
  * `formData` 后端可处理的数据
  * `rst.origin` 也就是file对象，里面存了一些图片文件的信息，例如大小，日期等。
  * `rst.base64` 生成后的图片base64，后端可以处理此字符串为图片（建议用formData代替）
  * `rst.fileLen` 生成后的图片的大小，后端可以通过此值来校验是否传输完整

* `catch(err)`

* `always()`

## 一个例子
```js
document.querySelector('input').addEventListener('change', function () {
    // this.files[0] 是用户选择的文件
    lrz(this.files[0], {width: 1024})
        .then(function (formData, rst) {
            // 把处理的好的图片给用户看看呗

            var img = new Image();
            img.src = rst.base64;

            img.onload = function () {
                document.body.appendChild(img);
            };

            return rst;
        })

        .then(function (formData, rst) {
            // 这里该上传给后端啦

            // 原生ajax上传代码，所以看起来特别多 ╮(╯_╰)╭，但保证能用
            // 其他框架，例如ajax处理formData略有不同，请自行google，baidu。
            var xhr = new XMLHttpRequest();
            xhr.open('POST', 'http://localhost:5000/');

            xhr.onload = function () {
                if (xhr.status === 200) {
                    // 上传成功
                } else {
                    // 处理错误
                }

                console.log(xhr.status);
            };

            xhr.onerror = function () {
                // 处理错误
                console.log('error');
            };

            xhr.upload.onprogress = function (e) {
                // 上传进度
                var percentComplete = ((e.loaded / e.total) || 0) * 100;
                console.log(percentComplete);
            };

            // 添加参数和触发上传
            formData.append('a', '我是参数');
            xhr.send(formData);

            return rst;
        })

        .catch(function (err) {
            // 万一出错了，这里可以捕捉到错误信息
            // 而且以上的then都不会执行

            alert(err);
        })

        .always(function () {
            // 不管是成功失败，这里都会执行
        });
});
```

## 其他
[演示地址](http://think2011.github.io/localResizeIMG4/test/)