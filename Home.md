pay/index.php 就是自己处理支付的入口文件，在这里传入支付名称， 调用 `$class = new \Service\Pay();` 类，然后执行 `$pay_result = $class->setPayName($pay_name)->pay();`  方法即可。
每一个类中，我都有调用基类 Controller,如果又报错，则直接在本类中使用 `$this->errMessage ='报错信息'; return false;`,然后在外部调用本类的 `getMessage()` 方法即可获取报错
````
<?php

/**
 * Class Controller
 */
class Controller
{
    /**
     * 报错信息
     * @var string
     */
    protected $errMessage;


    /**
     * 获取报错
     * @return string
     */
    public function getErrMessage()
    {
        if ($this->errMessage) {
            return $this->errMessage;
        }
        return '没有填写错误信息';
    }
}
````