原因：自己定义的密码名称和系统承认的名称不一致，例如shop_password；  

解决方法：让系统知道我自定义的shop_password就是系统的password；  

在model 里添加:  

    public function getAuthPassword () {  
  
      return $this->shop_password;  
  
    }  