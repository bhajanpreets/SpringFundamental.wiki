Welcome to the SpringFundamental wiki!

Wiring by reference:

    <beans>
	<bean name="employeeRepository" class="com.bhajan.repository.EmployeeRepositoryStubImpl"></bean>
	<bean name="employeeService" class="com.bhajan.service.EmployeeServiceImpl">
		<property name="employeeRepository" ref="employeeRepository"></property>
	</bean>
    </beans>

Wiring by constructor:



